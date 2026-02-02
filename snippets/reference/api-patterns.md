# API Patterns Reference

Copy-paste patterns for data fetching and API integration.

## Basic Fetch

### GET Request

```typescript
async function fetchData<T>(url: string): Promise<T> {
  const response = await fetch(url);
  
  if (!response.ok) {
    throw new Error(`HTTP error: ${response.status}`);
  }
  
  return response.json();
}

// Usage
const users = await fetchData<User[]>('/api/users');
```

### POST Request

```typescript
async function postData<T>(url: string, data: unknown): Promise<T> {
  const response = await fetch(url, {
    method: 'POST',
    headers: {
      'Content-Type': 'application/json',
    },
    body: JSON.stringify(data),
  });
  
  if (!response.ok) {
    throw new Error(`HTTP error: ${response.status}`);
  }
  
  return response.json();
}

// Usage
const newUser = await postData<User>('/api/users', { name: 'John' });
```

### With AbortController (Cancellation)

```typescript
async function fetchWithTimeout<T>(url: string, timeout = 5000): Promise<T> {
  const controller = new AbortController();
  const timeoutId = setTimeout(() => controller.abort(), timeout);
  
  try {
    const response = await fetch(url, { signal: controller.signal });
    
    if (!response.ok) {
      throw new Error(`HTTP error: ${response.status}`);
    }
    
    return response.json();
  } finally {
    clearTimeout(timeoutId);
  }
}
```

## API Client

### Typed API Client

```typescript
class APIClient {
  private baseUrl: string;
  private headers: HeadersInit;
  
  constructor(baseUrl: string, headers: HeadersInit = {}) {
    this.baseUrl = baseUrl;
    this.headers = {
      'Content-Type': 'application/json',
      ...headers,
    };
  }
  
  private async request<T>(
    endpoint: string,
    options?: RequestInit
  ): Promise<T> {
    const response = await fetch(`${this.baseUrl}${endpoint}`, {
      ...options,
      headers: {
        ...this.headers,
        ...options?.headers,
      },
    });
    
    if (!response.ok) {
      const error = await response.json().catch(() => ({}));
      throw new APIError(response.status, error.message || 'Request failed');
    }
    
    return response.json();
  }
  
  get<T>(endpoint: string): Promise<T> {
    return this.request<T>(endpoint);
  }
  
  post<T>(endpoint: string, data: unknown): Promise<T> {
    return this.request<T>(endpoint, {
      method: 'POST',
      body: JSON.stringify(data),
    });
  }
  
  put<T>(endpoint: string, data: unknown): Promise<T> {
    return this.request<T>(endpoint, {
      method: 'PUT',
      body: JSON.stringify(data),
    });
  }
  
  delete<T>(endpoint: string): Promise<T> {
    return this.request<T>(endpoint, { method: 'DELETE' });
  }
}

class APIError extends Error {
  constructor(public status: number, message: string) {
    super(message);
    this.name = 'APIError';
  }
}

// Usage
const api = new APIClient('https://api.example.com');
const users = await api.get<User[]>('/users');
```

## React Patterns

### useFetch Hook

```typescript
function useFetch<T>(url: string) {
  const [data, setData] = useState<T | null>(null);
  const [loading, setLoading] = useState(true);
  const [error, setError] = useState<Error | null>(null);

  useEffect(() => {
    const controller = new AbortController();
    
    async function fetchData() {
      try {
        setLoading(true);
        setError(null);
        
        const response = await fetch(url, { signal: controller.signal });
        
        if (!response.ok) {
          throw new Error(`HTTP error: ${response.status}`);
        }
        
        const json = await response.json();
        setData(json);
      } catch (err) {
        if (err instanceof Error && err.name !== 'AbortError') {
          setError(err);
        }
      } finally {
        setLoading(false);
      }
    }
    
    fetchData();
    
    return () => controller.abort();
  }, [url]);

  return { data, loading, error };
}

// Usage
function UserList() {
  const { data: users, loading, error } = useFetch<User[]>('/api/users');
  
  if (loading) return <Spinner />;
  if (error) return <Error message={error.message} />;
  
  return <ul>{users?.map(user => <li key={user.id}>{user.name}</li>)}</ul>;
}
```

## TanStack Query

### Query Hook

```typescript
import { useQuery } from '@tanstack/react-query';

function useUsers() {
  return useQuery({
    queryKey: ['users'],
    queryFn: async () => {
      const response = await fetch('/api/users');
      if (!response.ok) throw new Error('Failed to fetch users');
      return response.json() as Promise<User[]>;
    },
    staleTime: 5 * 60 * 1000, // 5 minutes
  });
}

// Usage
function UserList() {
  const { data: users, isLoading, error } = useUsers();
  
  if (isLoading) return <Spinner />;
  if (error) return <Error message={error.message} />;
  
  return <ul>{users?.map(user => <li key={user.id}>{user.name}</li>)}</ul>;
}
```

### Mutation Hook

```typescript
import { useMutation, useQueryClient } from '@tanstack/react-query';

function useCreateUser() {
  const queryClient = useQueryClient();
  
  return useMutation({
    mutationFn: async (newUser: CreateUserInput) => {
      const response = await fetch('/api/users', {
        method: 'POST',
        headers: { 'Content-Type': 'application/json' },
        body: JSON.stringify(newUser),
      });
      if (!response.ok) throw new Error('Failed to create user');
      return response.json() as Promise<User>;
    },
    onSuccess: () => {
      queryClient.invalidateQueries({ queryKey: ['users'] });
    },
  });
}

// Usage
function CreateUserForm() {
  const { mutate, isPending } = useCreateUser();
  
  const handleSubmit = (data: CreateUserInput) => {
    mutate(data, {
      onSuccess: () => toast.success('User created!'),
      onError: (error) => toast.error(error.message),
    });
  };
  
  return <form onSubmit={handleSubmit}>...</form>;
}
```

## Next.js Patterns

### Server Action

```typescript
// app/actions/users.ts
'use server'

import { revalidatePath } from 'next/cache';
import { z } from 'zod';

const CreateUserSchema = z.object({
  name: z.string().min(1, 'Name is required'),
  email: z.string().email('Invalid email'),
});

export async function createUser(formData: FormData) {
  const rawData = {
    name: formData.get('name'),
    email: formData.get('email'),
  };
  
  const validated = CreateUserSchema.safeParse(rawData);
  
  if (!validated.success) {
    return { error: validated.error.flatten().fieldErrors };
  }
  
  try {
    await db.users.create({ data: validated.data });
    revalidatePath('/users');
    return { success: true };
  } catch (error) {
    return { error: { _form: ['Failed to create user'] } };
  }
}

// Usage in component
function CreateUserForm() {
  const [state, formAction] = useFormState(createUser, null);
  
  return (
    <form action={formAction}>
      <input name="name" />
      {state?.error?.name && <span>{state.error.name}</span>}
      <input name="email" type="email" />
      {state?.error?.email && <span>{state.error.email}</span>}
      <button type="submit">Create</button>
    </form>
  );
}
```

### Route Handler

```typescript
// app/api/users/route.ts
import { NextRequest, NextResponse } from 'next/server';

export async function GET(request: NextRequest) {
  const searchParams = request.nextUrl.searchParams;
  const page = parseInt(searchParams.get('page') || '1');
  
  try {
    const users = await db.users.findMany({
      skip: (page - 1) * 10,
      take: 10,
    });
    
    return NextResponse.json(users);
  } catch (error) {
    return NextResponse.json(
      { error: 'Failed to fetch users' },
      { status: 500 }
    );
  }
}

export async function POST(request: NextRequest) {
  try {
    const body = await request.json();
    
    const user = await db.users.create({ data: body });
    
    return NextResponse.json(user, { status: 201 });
  } catch (error) {
    return NextResponse.json(
      { error: 'Failed to create user' },
      { status: 500 }
    );
  }
}
```

## Error Handling

### Typed API Errors

```typescript
type APIErrorCode = 
  | 'VALIDATION_ERROR'
  | 'NOT_FOUND'
  | 'UNAUTHORIZED'
  | 'FORBIDDEN'
  | 'INTERNAL_ERROR';

class APIError extends Error {
  constructor(
    public code: APIErrorCode,
    message: string,
    public status: number,
    public details?: Record<string, unknown>
  ) {
    super(message);
    this.name = 'APIError';
  }
  
  static notFound(resource: string) {
    return new APIError('NOT_FOUND', `${resource} not found`, 404);
  }
  
  static validation(errors: Record<string, string[]>) {
    return new APIError('VALIDATION_ERROR', 'Validation failed', 400, { errors });
  }
  
  static unauthorized() {
    return new APIError('UNAUTHORIZED', 'Authentication required', 401);
  }
}

// Usage
async function getUser(id: string) {
  const user = await db.users.findUnique({ where: { id } });
  
  if (!user) {
    throw APIError.notFound('User');
  }
  
  return user;
}
```

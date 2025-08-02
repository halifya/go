# Go Type Design: Model vs Request Structs

## หลักการออกแบบ Types

### Model Struct (Database/Domain)
- ใช้ pointer types สำหรับ fields ที่อาจเป็น NULL ใน database
- Reflect ความจริงของข้อมูลใน storage layer

### Request Struct (API Input)
- ใช้ pointer types เพื่อแยกระหว่าง "ไม่ส่งมา" กับ "ส่งมาเป็น zero value"
- Support partial updates (PATCH operations)

## ตัวอย่างการออกแบบ

### 1. Database Model
```go
type User struct {
    ID          int        `json:"id" db:"id"`
    Email       string     `json:"email" db:"email"`          // required
    Name        string     `json:"name" db:"name"`            // required
    Bio         *string    `json:"bio" db:"bio"`              // nullable in DB
    Avatar      *string    `json:"avatar" db:"avatar"`        // nullable in DB
    Age         *int       `json:"age" db:"age"`              // nullable in DB
    IsActive    bool       `json:"is_active" db:"is_active"`  // required, default false
    CreatedAt   time.Time  `json:"created_at" db:"created_at"`
    UpdatedAt   *time.Time `json:"updated_at" db:"updated_at"` // nullable
}
```

### 2. Create Request (POST)
```go
type CreateUserRequest struct {
    Email    string  `json:"email" validate:"required,email"`
    Name     string  `json:"name" validate:"required,min=1"`
    Bio      *string `json:"bio,omitempty"`       // optional
    Avatar   *string `json:"avatar,omitempty"`    // optional
    Age      *int    `json:"age,omitempty" validate:"omitempty,min=0,max=150"`
    IsActive *bool   `json:"is_active,omitempty"` // optional, default false
}
```

### 3. Update Request (PATCH)
```go
type UpdateUserRequest struct {
    Email    *string `json:"email,omitempty" validate:"omitempty,email"`
    Name     *string `json:"name,omitempty" validate:"omitempty,min=1"`
    Bio      *string `json:"bio,omitempty"`     // อาจเป็น nil เพื่อ clear value
    Avatar   *string `json:"avatar,omitempty"`  
    Age      *int    `json:"age,omitempty" validate:"omitempty,min=0,max=150"`
    IsActive *bool   `json:"is_active,omitempty"`
}
```

## การแปลงระหว่าง Types

### Helper Functions
```go
// Pointer helpers
func StringPtr(s string) *string { return &s }
func IntPtr(i int) *int { return &i }
func BoolPtr(b bool) *bool { return &b }

// Safe dereference
func StringValue(ptr *string) string {
    if ptr != nil {
        return *ptr
    }
    return ""
}

func IntValue(ptr *int) int {
    if ptr != nil {
        return *ptr
    }
    return 0
}
```

### Conversion Functions
```go
func (req *CreateUserRequest) ToModel() *User {
    user := &User{
        Email:     req.Email,
        Name:      req.Name,
        Bio:       req.Bio,
        Avatar:    req.Avatar,
        Age:       req.Age,
        CreatedAt: time.Now(),
    }
    
    // Handle optional boolean with default
    if req.IsActive != nil {
        user.IsActive = *req.IsActive
    } else {
        user.IsActive = false // default
    }
    
    return user
}

func (req *UpdateUserRequest) ApplyToModel(user *User) {
    if req.Email != nil {
        user.Email = *req.Email
    }
    if req.Name != nil {
        user.Name = *req.Name
    }
    if req.Bio != nil {
        user.Bio = req.Bio // อาจเป็น nil เพื่อ clear
    }
    if req.Avatar != nil {
        user.Avatar = req.Avatar
    }
    if req.Age != nil {
        user.Age = req.Age
    }
    if req.IsActive != nil {
        user.IsActive = *req.IsActive
    }
    
    now := time.Now()
    user.UpdatedAt = &now
}
```

## Patterns สำหรับ Different Use Cases

### 1. Required Field ที่อาจมี Zero Value
```go
type Product struct {
    Name  string  // required
    Price float64 // required, 0 is valid price
}

type CreateProductRequest struct {
    Name  string   `json:"name" validate:"required"`
    Price *float64 `json:"price" validate:"required,min=0"` // pointer เพื่อบังคับให้ส่งมา
}
```

### 2. Optional Field ที่ต้องการ Clear Value
```go
type UpdateProfileRequest struct {
    Bio *string `json:"bio,omitempty"` // nil = don't update, "" = clear bio
}

func (req *UpdateProfileRequest) ApplyToModel(user *User) {
    if req.Bio != nil {
        if *req.Bio == "" {
            user.Bio = nil // clear the bio
        } else {
            user.Bio = req.Bio
        }
    }
    // ไม่ส่ง bio มา = ไม่อัพเดท
}
```

### 3. Nested Optional Objects
```go
type Address struct {
    Street   string `json:"street"`
    City     string `json:"city"`
    Country  string `json:"country"`
}

type User struct {
    Name    string   `json:"name"`
    Address *Address `json:"address,omitempty"` // optional nested object
}

type UpdateUserRequest struct {
    Name    *string  `json:"name,omitempty"`
    Address *Address `json:"address,omitempty"` // nil = don't update, {} = set address
}
```

## Validation Strategies

### 1. Using go-playground/validator
```go
type CreateUserRequest struct {
    Email string  `json:"email" validate:"required,email"`
    Age   *int    `json:"age" validate:"omitempty,min=18,max=100"`
}

// Custom validation
func (req *CreateUserRequest) Validate() error {
    if err := validator.New().Struct(req); err != nil {
        return err
    }
    
    // Custom business logic
    if req.Age != nil && *req.Age < 13 {
        return errors.New("age must be at least 13")
    }
    
    return nil
}
```

### 2. Manual Validation
```go
func (req *UpdateUserRequest) Validate() error {
    if req.Email != nil && *req.Email == "" {
        return errors.New("email cannot be empty")
    }
    
    if req.Age != nil && (*req.Age < 0 || *req.Age > 150) {
        return errors.New("age must be between 0 and 150")
    }
    
    return nil
}
```

## JSON Handling Tips

### 1. Omitempty vs Nil
```go
type Response struct {
    Data    *UserData `json:"data,omitempty"`    // ไม่แสดงถ้า nil
    Message *string   `json:"message,omitempty"` // ไม่แสดงถ้า nil
    Error   *string   `json:"error,omitempty"`   // ไม่แสดงถ้า nil
}
```

### 2. Custom JSON Marshaling (Advanced)
```go
type NullableString struct {
    String string
    Valid  bool
}

func (ns *NullableString) UnmarshalJSON(data []byte) error {
    if string(data) == "null" {
        ns.Valid = false
        return nil
    }
    
    if err := json.Unmarshal(data, &ns.String); err != nil {
        return err
    }
    
    ns.Valid = true
    return nil
}
```

## Quick Decision Guide

| Scenario | Model Type | Request Type | Reason |
|----------|------------|--------------|---------|
| Required field | `string` | `string` | Always has value |
| Optional in DB | `*string` | `*string` | May be NULL |
| Has default value | `bool` | `*bool` | Distinguish unset vs false |
| Partial update | `string` | `*string` | Know what to update |
| Clear nullable field | `*string` | `*string` | nil = clear value |

## Remember
- **Model**: Reflect database reality
- **Request**: Support API requirements
- **Always validate** pointer fields before dereferencing
- **Use helper functions** for cleaner code
- **Consider business logic** when choosing types
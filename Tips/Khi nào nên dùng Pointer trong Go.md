---
title: "Khi nào nên dùng Pointer trong Go?"
tags:
  - golang
  - beginner
  - pointer
  - tips
created: 2026-06-07
---

# [Beginner] Khi nào nên dùng Pointer trong Go?

> Một trong những quyết định ảnh hưởng nhiều nhất tới chất lượng code.

Sau khi học Go một thời gian, hầu hết mọi người đều gặp tình huống này:

```go
func Update(user User)
```

hay:

```go
func Update(user *User)
```

Dùng value hay pointer? Thoạt nhìn có vẻ chỉ khác nhau một dấu `*`, nhưng thực tế đây là một quyết định ảnh hưởng tới:

- Hiệu năng
- Memory usage
- Khả năng đọc code
- Mức độ an toàn của dữ liệu
- Nguy cơ phát sinh bug

Đây cũng là chủ đề mà rất nhiều lập trình viên Go tranh luận trong nhiều năm qua. Điều thú vị là không có một quy tắc kiểu:

> Luôn dùng pointer

hay:

> Luôn dùng value

Thay vào đó, bạn cần hiểu cách Go hoạt động phía sau để đưa ra lựa chọn phù hợp.

## 1. Trước tiên phải hiểu: Pointer là gì?

Pointer đơn giản là một biến chứa địa chỉ của một vùng nhớ khác.

Ví dụ:

```go
x := 10

p := &x
```

Lúc này:

```text
x = 10
p -> địa chỉ của x
```

Ta có thể truy cập giá trị thông qua pointer:

```go
fmt.Println(*p)

// Output: 10
```

Hoặc thay đổi trực tiếp giá trị:

```go
*p = 20
fmt.Println(x)

// Output: 20
```

Pointer không chứa dữ liệu. Pointer chỉ chứa địa chỉ nơi dữ liệu đang nằm.

## 2. Sai lầm phổ biến nhất: "Struct nào cũng dùng pointer"

Rất nhiều người mới học Go thấy các project production dùng pointer ở khắp nơi:

```go
func CreateUser(u *User)
func UpdateOrder(o *Order)
func SaveConfig(c *Config)
```

Sau đó kết luận:

> Go nên dùng pointer cho mọi thứ

Đây là một hiểu lầm khá phổ biến. Pointer không phải lúc nào cũng tốt hơn value. Trong nhiều trường hợp, value thậm chí còn dễ đọc và an toàn hơn.

## 3. Dùng pointer khi cần thay đổi dữ liệu gốc

Đây là use case phổ biến nhất.

Ví dụ:

```go
type User struct {
	Name string
}
```

Nếu dùng value:

```go
func Rename(u User) {
	u.Name = "Bob"
}
```

Thì struct sẽ bị copy. Object gốc không thay đổi.

```go
user := User{Name: "Alice"}

Rename(user)

fmt.Println(user.Name)

// Output: Alice
```

Nếu muốn thay đổi object thật:

```go
func Rename(u *User) {
	u.Name = "Bob"
}

// Output: Bob
```

Khi function cần mutate state, pointer thường là lựa chọn phù hợp.

## 4. Dùng pointer với struct lớn

Giả sử:

```go
type Report struct {
	Data [100000]int
}
```

Nếu truyền:

```go
func Process(r Report)
```

Mỗi lần gọi function, `100000` phần tử sẽ bị copy. Điều này có thể rất tốn CPU và memory.

Khi dùng pointer:

```go
func Process(r *Report)
```

Go chỉ copy địa chỉ memory thay vì toàn bộ dữ liệu. Đây là lý do hầu hết struct lớn trong production thường dùng pointer receiver.

## 5. Dùng pointer khi struct chứa mutex

Ví dụ:

```go
type Counter struct {
	mu sync.Mutex
	n  int
}
```

Nếu truyền value:

```go
func Process(c Counter)
```

Bạn sẽ copy luôn cả mutex và điều này cực kỳ nguy hiểm. Go thậm chí còn có cảnh báo `copylocks` trong `go vet`.

Các struct chứa những thành phần sau gần như luôn nên dùng pointer:

- `sync.Mutex`
- `sync.RWMutex`
- `sync.Cond`
- `sync.Once`
- Atomic types

## 6. Dùng pointer receiver cho method thay đổi state

Ví dụ:

```go
type BankAccount struct {
	Balance int
}
```

Method:

```go
func (a *BankAccount) Deposit(amount int) {
	a.Balance += amount
}
```

Nếu dùng value receiver:

```go
func (a BankAccount) Deposit(amount int)
```

Thì chỉ thay đổi bản copy. Không thay đổi account thật.

Một nguyên tắc rất phổ biến:

> Method thay đổi state => Pointer receiver

## 7. Khi nào KHÔNG nên dùng pointer?

Đây là phần ít được nhắc tới hơn. Không phải struct nào cũng cần pointer.

Ví dụ:

```go
type Point struct {
	X int
	Y int
}
```

Struct này rất nhỏ, chỉ vài byte. Dùng value thường đơn giản hơn:

```go
func Distance(p Point)
```

so với:

```go
func Distance(p *Point)
```

Dùng value cũng tránh tạo side effect bất ngờ.

## 8. Immutable data thường nên dùng value

Ví dụ:

```go
type Currency struct {
	Amount int64
}
```

Nếu object được xem như giá trị thuần túy, hay value object:

```text
USD 100
EUR 200
```

Thì value semantics thường hợp lý hơn. Bạn sẽ tránh được các bug kiểu:

```go
a := currency
b := a

b.Amount = 999
```

Trong trường hợp dùng chung object bằng pointer, việc sửa `b` có thể vô tình làm thay đổi object gốc.

## 9. Pointer không phải lúc nào cũng nhanh hơn

Đây là điều khá nhiều người bất ngờ. Nhiều người nghĩ:

> Pointer luôn nhanh hơn copy

Điều này không đúng trong mọi trường hợp.

Với struct rất nhỏ:

```go
type Point struct {
	X int
	Y int
}
```

Copy `16 bytes` thường rẻ hơn các chi phí có thể đi kèm với pointer:

- Dereference pointer
- Cache miss
- Heap allocation

Đây là lý do benchmark mới là câu trả lời cuối cùng. Đừng tối ưu dựa trên cảm giác.

## 10. Pointer và Escape Analysis

Ví dụ:

```go
func NewUser() *User {
	u := User{}
	return &u
}
```

Go compiler sẽ quyết định:

> `u` có cần nằm trên heap không?

Thông qua escape analysis, pointer đôi khi khiến object chuyển từ stack sang heap:

```text
stack -> heap
```

Điều này làm tăng áp lực cho Garbage Collector.

Vì vậy:

> Dùng pointer không phải lúc nào cũng tiết kiệm memory.

## 11. Rule thực tế trong các dự án Go

Thông thường bạn sẽ thấy:

- Struct nhỏ, immutable -> dùng value
- `time.Time`
- `url.URL`
- `Point`
- Service -> dùng pointer
- `UserService`
- `OrderService`
- `PaymentService`
- Repository -> dùng pointer
- `UserRepository`
- Struct chứa mutex -> pointer
- Method mutate state -> pointer receiver

## 12. Một lỗi phổ biến

Ví dụ:

```go
type Counter struct {
	Value int
}

func (c Counter) Increment() {
	c.Value++
}
```

Nhìn có vẻ đúng, nhưng:

```go
counter.Increment()
```

sẽ không thay đổi gì cả vì method đang làm việc trên bản copy. Đây là bug rất thường gặp với người mới học Go.

## Tổng kết

Pointer là một công cụ cực kỳ quan trọng trong Go. Nhưng nó không phải lựa chọn mặc định cho mọi trường hợp.

Dùng pointer đúng lúc sẽ giúp:

- Tránh copy dữ liệu lớn
- Thay đổi state hiệu quả
- Giảm chi phí bộ nhớ

Ngược lại, lạm dụng pointer có thể làm code khó hiểu hơn, tăng coupling và thậm chí ảnh hưởng tới hiệu năng.

## Takeaway

Nếu phải nhớ một nguyên tắc duy nhất:

> Đừng dùng pointer vì "người khác dùng pointer".

Hãy dùng pointer khi bạn thực sự cần chia sẻ hoặc thay đổi cùng một dữ liệu.

Trong Go, value là lựa chọn mặc định. Pointer là công cụ để giải quyết những trường hợp đặc biệt. Hiểu được sự khác biệt này là một bước tiến rất lớn từ "biết Go" sang "viết Go tốt".

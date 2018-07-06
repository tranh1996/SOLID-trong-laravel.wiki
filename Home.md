### SOLID
**SOLID** là từ viết tắt được đưa ra bởi Michael Feathers, là những nguyên lý thiết kế cơ bản trong lập trình hướng đối tượng. Bằng việc viết theo các nguyên lý này các project sẽ dễ đọc, dễ test, dễ bảo trì. Nó bao gồm:
* S: Nguyên lý chịu trách nhiệm duy nhất.
* O: Nguyên lý đóng mở.
* L: Nguyên lý thay thế Liskov.
* I: Nguyên lý phân tách interface
* D: Nguyên lý đảo ngược dependencies  
1. Nguyên lý chịu trách nhiệm duy nhất (Single responsibility principle)
   
  
  Mỗi một class nên giữ một trách nhiệm, một chức năng duy nhất. Nếu có quá nhiều chức năng trong một class thì khi thay đổi gì đó mình không biết được hết những ảnh hưởng của nó đến cách chức năng khác trong các module liên quan.  
 ```PHP
class UserManager {
    public function readDataFromDB()
    {
        //
    }

    public function processData()
    {
        //
    }
    
    public function print()
    {
        //
    }
}
```

  Với class trên ta thấy có 3 chức năng đọc dữ liệu từ db, xử lý, in dữ liệu của User. Do đó, khi ta thay đổi CSDL, thay đổi cách in kết quả thì ta sẽ phải sửa class này. Càng về sau class càng phình to hơn. Áp dụng nguyện lý trên ta tách thành 3 class với các chức năng riêng như vậy sẽ dễ cho việc kiểm soát dữ liệu hơn.  
 ```PHP
class UserConnectDb {
    public function readDataFromDB()
    {
        //
    }

}

class UserProcess {
    public function processData()
    {
        //
    }

}

class UserShow {    
    public function print()
    {
        //
    }

}
```
2. Nguyên lý đóng mở (Open/closed principle)
  
  Nội dung của nguyên lý này là cho phép ta mở rộng, thêm các tính năng, thành phần mới mà không được thay đổi code hiện tại.
```PHP
class Square {

    public $length;

    public function __construct($length) {
        $this->length = $length;
    }
}

class Circle {

    public $radius;

    public function __construct($radius) {
        $this->radius = $radius;
    }
}

class primeterCalculator {

    protected $shapes;

    public function __construct($shapes = array()) {
        $this->shapes = $shapes;
    }

    public function result() {

        foreach ($this->shapes as $shape) {
            if (is_a($shape, 'Square')) {
                $primeter[] = 4 * $shape->length;
            } else if (is_a($shape, 'Circle')) {
                $primeter[] = 2 * 3.14 * $shape->radius;
            }
        }
        return $primeter;
    }
}

```
  Với các class trên ta thấy để tính thêm được chu vi của một hình (ví dụ là tam giác)ta phải thêm một lệnh if trong function result để định nghĩa công thức của nó. Để chỉnh sửa lại theo đúng nguyên lý trên thì ta phải định nghĩa một lớp cha sau đó cho các lớp con kế thừa hoặc override lên hàm tính diện tích của lớp cha. Cụ thể như sau:


 ```PHP
class Shape {
    public $edges;
   
    public function __construct ($edges = array()) 
    {
        $this->edges = $edges;
    } 
  
    public function perimeterCaculator()
    { 
        $primeter = 0;
        foreach ($this->edges as $edge) {
            $primeter = $primeter + $edge;  
        }
        return $primeter;
    }

}

class Square extends Shape {
    public $height;

    public function __construct($height = array()) 
    {
        parent::__construct($height);
        $this->height = $height;
    }
    
    public function perimeterCaculator() 
    {
        return $this->perimeterCaculator();
    }
   
}

class Circle extends Shape {    
    public $radius;

    public function __construct($radius) 
    {
        $this->radius = $radius;
    }

    public function perimeterCaculator() 
    {
        return 2 * 3.14 * $this->radius;
    }
}

```

3. Nguyên lý thay thế Liskov (Liskov substitution principle)  
Trong một chương trình, các object của class con có thể thay thế class cha mà không làm thay đổi tính đúng đắn của chương trình. Để dễ hiểu hơn, nếu bạn có một class cha và một class con, sau đó class cha và class con có thể được sử dụng hoán đổi cho nhau mà không sai kết quả trả về. Điều đó thể hiện rõ hơn trong ví dụ sau:
```PHP
class Rectangle {

    public $width;
    public $height;

    public function setWidth($width) {
        $this->width = $width;
    }

    public function setHeight($height) {
        $this->height= $height;
    }

    public function area() {
        return $this->width * $this->height;
    }

}

class Square extends Rectangle { 

    public function setWidth($width) {
        $this->width = $width;
        $this->height = $width;
    }

    public function setHeight($height) {
        $this->width = $height;
        $this->height = $height;
    }    
}

$rect = new Rectangle();
$rect->setWidth(10);
$rect->setHeight(20);
echo $rect->area(); // Kết quả là 10 * 20

$square = new Square(); 
$square->setWidth(10);
$square->setHeight(20);
echo $square->area(); // Kết quả 20 * 20, như vậy class Square đã sửa định nghĩa class cha Rectangle

```
Để áp dụng đúng nguyên lý ta sửa lại như sau:  
```PHP
abstract class Shape
{
    abstract public function area(): int;
}

class Rectangle extends Shape
{
    private $width;
    private $height;

    public function __construct(int $width, int $height)
    {
        $this->width = $width;
        $this->height = $height;
    }

    public function area(): int
    {
        return $this->width * $this->height;
    }
}

class Square extends Shape
{
    private $length;

    public function __construct(int $length)
    {
        $this->length = $length;
    }

    public function area(): int
    {
        return pow($this->length, 2);
    }
}

```
Như vậy hàm tính diện tích của các class được định nghĩa riêng biệt.

4. Nguyên lý phân tách interface (Interface segregation principle)   
Nguyên lý được định nghĩa như sau:  
>Thay vì dùng 1 interface lớn, ta nên tách thành nhiều interface nhỏ, với nhiều mục đích cụ thể.  
  
Nguyên lý này khá dễ hiểu. Hãy tưởng tượng chúng ta có 1 interface lớn, khoảng 100 methods. Việc implements sẽ khá cực khổ, ngoài ra còn có thể dư thừa vì 1 class không cần dùng hết 100 method. Khi tách interface ra thành nhiều interface nhỏ, gồm các method liên quan tới nhau, việc implement và quản lý sẽ dễ hơn.

```PHP
interface Employee
{
    public function work(): void;

    public function eat(): void;
}

class Human implements Employee
{
    public function work(): void
    {
        // ....working
    }

    public function eat(): void
    {
        // ...... eating in lunch break
    }
}

class Robot implements Employee
{
    public function work(): void
    {
        //.... working much more
    }

    public function eat(): void
    {
        //.... robot can't eat, but it must implement this method
    }
}
```
Ở ví dụ trên ta thấy, class Robot không có hành động ăn, như vậy việc định nghĩa lại function eat() là không cần thiết. Do đó, ta có thể chỉnh sửa lại như sau:
```PHP
interface Workable
{
    public function work(): void;
}

interface Feedable
{
    public function eat(): void;
}

interface Employee extends Feedable, Workable
{
}

class Human implements Employee
{
    public function work(): void
    {
        // ....working
    }

    public function eat(): void
    {
        //.... eating in lunch break
    }
}

// robot can only work
class Robot implements Workable
{
    public function work(): void
    {
        // ....working
    }
}

```
5. Nguyên lý đảo ngược dependencies (Dependency inversion principle)  
Nguyên lý này đề cập 2 vấn đề cơ bản:
>* Module ở level cao hơn không nên phụ thuộc vào module ở level thấp hơn mà cả 2 nên phụ thuộc vào sự trừu tượng (abstractions).  
>* Sự trừu tượng (abstraction) không nên phụ thuộc vào chi tiết (details) mà ngược lại chi tiết nên phụ thuộc vào sự trừu tượng.  

Có thể hiểu nguyên lí này như sau: những thành phần trong 1 chương trình chỉ nên phụ thuộc vào những cái trừu tượng (abstraction). Những thành phần trừu tượng không nên phụ thuộc vào các thành phần mang tính cụ thể mà nên ngược lại.
Những cái trừu tượng (abstraction) là những cái ít thay đổi và biến động, nó tập hợp những đặc tính chung nhất của những cái cụ thể. Những cái cụ thể dù khác nhau thế nào đi nữa đều tuân theo các quy tắc chung mà cái trừu tượng đã định ra. Việc phụ thuộc vào cái trừu tượng sẽ giúp chương trình linh động và thích ứng tốt với các sự thay đổi diễn ra liên tục.

**Ví dụ:**
* Đặt vấn đề: Ta cần 1 lớp đảm nhiệm chức năng thông báo khi nhận được 1 event từ hệ thống. Thiết kế ban đầu có dạng như sau:
```PHP
class Notice
{
    public function pushNotification()
    {
        //push notic
    }
}

class EventListener
{
    public function listen($event)
    {
        $notice = new Notice;
        $notice->pushNotification();
    }
}
```
Như thiết kế này lớp EventListener muốn hoạt động thì phụ thuộc vào lớp Notice.

Khi yêu cầu thay đổi ta cần 1 số event thì thông báo 1 số event thì ghi lại log. Lúc này ta thêm 1 lớp LogWriter và sửa code của hàm listen():

```PHP
class LogWriter
{
    public function writeLog()
    {
        // write something
    }
}

class EventListener
{
    public function listen($event)
    {
        if($event == 'notice') {
            $notice = new Notice;
            $notice->pushNotification();
        } elseif($event == 'write') {
            $writer = new LogWriter;
            $writer->writeLog();
        }
    }
}
```

Như vậy với mỗi yêu cầu tăng thêm lớp EventListener sẽ càng phụ thuộc nhiều lớp, đồng thời phải sửa hàm listen() nhiều lần điều này vi phạm nguyên lý OCP (nguyên lý mở rộng - hạn chế).
* Giải pháp
   * Xây dựng 1 interface Handler, các lớp cụ thể Notice, LogWriter sẽ implements Handler.
   * Lớp EventListener phụ thuộc vào Handler thay vì các lớp cụ thể Notice, LogWriter.

```PHP
interface Handler
{
    public function fire();
}

class Notice implements Handler
{
    public function fire()
    {
        //push notic
    }
}

class LogWriter implements Handler
{
    public function fire()
    {
        // write something
    }
}

class EventListener
{
    public function listen(Handler $event)
    {
        $event->fire();
    }
}
```
Như vậy lớp EventListener không còn phụ thuộc vào các lớp cụ thể mà chỉ phụ thuộc vào 1 lớp trừu tượng Handler, ta có thể thêm các lớp cụ thể mà không hề ảnh hưởng đến lớp EventListener.    

Tài liệu tham khảo:  
[1]: https://viblo.asia/p/cac-phuong-phap-thiet-ke-huong-doi-tuong-solid-DZrGNDgrkVB  
[2]: https://github.com/codeatnyte/clean-code-php#m%E1%BB%A5c-l%E1%BB%A5c  
[3]: https://allaravel.com/laravel-tutorials/solid-5-nguyen-ly-vang-trong-thiet-ke-huong-doi-tuong/  
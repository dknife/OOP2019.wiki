### Circle.java
``` java
public class Circle {
	private float radius;
	
	// 생성자 - constructor
	// 인자 없는 생성자
	public Circle() {
		radius = 1.0f;		
	}
	// 인자가 있는 생성자
	public Circle(float initRadius) {
		radius = initRadius;
	}
	
	public void setRadius(float r) {
		radius = r;
	}
	public float getArea( ) {
		return 3.14f*radius*radius;
	}
}
```

### Rectangle.java
``` java
public class Rectangle {
	private float width;
	private float height;
	
	
	public Rectangle() {
		
	}	
	public Rectangle(float iniW, float iniH) {
		width = iniW;
		height = iniH;
	}
	public void setSize(float w, float h) {
		width = w;
		height = h;
	}
	public float getArea() {
		return width*height;
	}
}
```

### ClassTest.java
``` java
public class ClassTest {
	
	public static void main(String[] argv) {
		System.out.println("this is main");
		
		Circle myCircle = new Circle(2.0f);
		Rectangle myRect = new Rectangle(2.3f, 3.2f);
		
		System.out.println("circle area = " + myCircle.getArea());
		System.out.println("rectangle area = " + myRect.getArea());
	}

}
```
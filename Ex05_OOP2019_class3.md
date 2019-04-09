### Circle.java
``` java
public class Circle {
	private float radius;
	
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
		
		Circle myCircle = new Circle();
		myCircle.setRadius(10.0f);
		
		Rectangle myRect = new Rectangle();
		myRect.setSize(2.3f,  3.2f);
		
		
		System.out.println("circle area = " + myCircle.getArea());
		System.out.println("rectangle area = " + myRect.getArea());
	}

}
```
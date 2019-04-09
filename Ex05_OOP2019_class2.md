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

### ClassTest.java
``` java
public class ClassTest {
	
	public static void main(String[] argv) {
		System.out.println("this is main");
		
		Circle myCircle = new Circle();
		myCircle.setRadius(10.0f);
		System.out.println("area = " + myCircle.getArea());
	}

}
```
``` java

public class Circle {
	// field (member data)
	public float radius;
	
	// method (member function)
	public float getArea() {
		return 3.14f*radius*radius;
	}
	
	public static void main(String[] argv) {
		
		Circle myCircle1 = new Circle();
		myCircle1.radius = 10.0f;
		Circle myCircle2 = new Circle();
		myCircle2.radius = 20.0f;
		
		float area1 = myCircle1.getArea();
		float area2 = myCircle2.getArea();
		
		System.out.println("area1 = "+area1+", area2 = " + area2);	
	}
}

```
### Point.java
``` java

public class Point {
	private int x,y;
	
	public Point() {
		x = y = -1;
	}
	public Point(int x, int y) {
		this.x = x;
		this.y = y;
	}
	
	public void set(int x, int y) {
		this.x = x; 
		this.y = y;
	}
	public void show() {
		System.out.println("point location: " + x + ","+ y);
	}
}
```

### ColorPoint.java
``` java

public class ColorPoint extends Point {
	// Point Class의 내용은 상속을 받았음
	
	// Extension ---
	String color;
	
	public ColorPoint() {			
	}
	public ColorPoint(int x, int y) {
		super(x,y);	
		color = "no color";	
	}
	
	public void setColor(String color) {
		this.color = color;
	}
	public void showColorPoint() {
		System.out.println(color);
		show();
	}
}
```


### Inheritance.java
``` java

public class InheritanceEx {
	
	public static void main(String[] arg) {
		Point p1 = new Point();
		p1.show();
		Point p2 = new Point(100,200);
		p2.show();
		
		ColorPoint p3 = new ColorPoint(500, 600);
		p3.setColor("red");
		p3.showColorPoint();
	}	
}
```
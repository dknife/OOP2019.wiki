#### Point.java
``` java
public class Point {
	private int x,y;
	
	public Point() {
		x = y = 0;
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

#### ColorPoint.java
``` java
public class ColorPoint extends Point {

}
```

#### inheritance.java
``` java
public class InheritanceEx {
	
	public static void main(String[] arg) {
		Point p1 = new Point();
		p1.set(5, 8);
		p1.show();
		
		ColorPoint p2 = new ColorPoint();
		p2.set(10, 10);
		p2.show();
	}	
}
```

## ColorPoint 개선

#### Point.java
``` java
public class Point {
	private int x,y;
	
	public Point() {
		x = y = 0;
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

#### ColorPoint.java
``` java
public class ColorPoint extends Point {
	// Point Class의 내용은 상속을 받았음
	
	// Extension ---
	String color;
	
	public void setColor(String color) {
		this.color = color;
	}
	public void showColorPoint() {
		System.out.println(color);
		show();
	}
}
```

#### inheritance.java
``` java
public class InheritanceEx {
	
	public static void main(String[] arg) {
		Point p1 = new Point();
		p1.set(5, 8);
		p1.show();
		
		ColorPoint p2 = new ColorPoint();
		p2.set(10, 10);
		p2.setColor("red");
		p2.showColorPoint();
	}	
}
```
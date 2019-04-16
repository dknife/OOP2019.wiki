### OverloadTest
``` java
public class OverloadTest {
	public static void main(String argv[]) {
		System.out.println("ready for method overloading");
		
		TestClass myClass = new TestClass();
		
		System.out.println(myClass.sum(1, 2));
		System.out.println(myClass.sum(1, 2, 3));
		System.out.println(myClass.sum(1.1, 2.2, 3.3));
		System.out.println(myClass.sum(1.1f, 2.2f, 3.3f));
		System.out.println(myClass.sum(1.1f, 2.2));
		System.out.println(myClass.sum(1.1, 2.2f));
		
	}
}
```

### TestClass
``` java
public class TestClass {
	public int sum(int a, int b) {
		System.out.println("int-int");
		return a+b;
	}
	
	public int sum(int a, int b, int c) {
		System.out.println("int-int-int");
		return a+b+c;
	}
	
	public double sum(double a, double b, double c) {
		System.out.println("double-double-double");
		return a+b+c;
	}
	
	public double sum(float a, float b, double c) {
		System.out.println("float-float-double");
		return a+b+c;
	}
	
	public double sum(float a, double b) {
		System.out.println("float-double");
		return a+b;
	}
	public double sum(double a, float b) {
		System.out.println("double-float");
		return a+b;
	}
}
```

```
ready for method overloading
int-int
3
int-int-int
6
double-double-double
6.6
float-float-double
6.6000001430511475
```
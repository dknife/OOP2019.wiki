``` java
import java.lang.Math;
// Math class를 사용할 수 있다.

public class VectorLength {
	public static void main(String argv[]) {
		
		double vector[] = { 1.0, 1.0 };
		double len = Math.sqrt(vector[0]*vector[0] + vector[1]*vector[1]);
			
		System.out.println("vector는 " + vector[0] +","+ vector[1] + "이며, 길이는 "+ len);
	}
}
```
### classArrayTest.java

``` java
import java.util.Scanner;

public class classArrayTest {
	
	static Scanner myScanner = new Scanner(System.in);
	
	public static void main(String[] argv) {
		
		System.out.println("몇 권의 책을 입력할 것입니까?");
		int nBooks = myScanner.nextInt();
		for(int i=0; i<nBooks; i++) {
			// input process
			System.out.println(i+1 + "번 책의 제목을 입력하세요");
			String title = myScanner.next();
			System.out.println(i+1 + "번 책의 저자를 입력하세요");
			String author = myScanner.next();
			System.out.println("processing... "+title+","+author);
		}
	}
}
```
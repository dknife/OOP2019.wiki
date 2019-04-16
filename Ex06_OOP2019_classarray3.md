### Book.java
``` java
public class Book {
	String title;
	String author;
	
	public Book() {
		this("", "");		
	}	
	public Book(String title) {
		this(title, "미상");
	}	
	public Book(String title, String author) {
		this.title = title;
		this.author = author;
	}
	public void show() {
		System.out.println(title +": by "+author);
	}
}
```


### classArrayTest.java
``` java
import java.util.Scanner;

public class classArrayTest {
	
	static Scanner myScanner = new Scanner(System.in);
	
	public static void main(String[] argv) {
		
		Book myBooks[];
		
		System.out.println("몇 권의 책을 입력할 것입니까?");
		int nBooks = myScanner.nextInt();
		myBooks = new Book[nBooks];
				
		for(int i=0; i<nBooks; i++) {
			// input process
			System.out.println(i+1 + "번 책의 제목을 입력하세요");
			String title = myScanner.next();
			System.out.println(i+1 + "번 책의 저자를 입력하세요");
			String author = myScanner.next();
			System.out.println("processing... "+title+","+author);
			myBooks[i] = new Book(title, author);
		}
		
		// books array 출력
		for(Book b : myBooks) {
			b.show();
		}
	}
}

```
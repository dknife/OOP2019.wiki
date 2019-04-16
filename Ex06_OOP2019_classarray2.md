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
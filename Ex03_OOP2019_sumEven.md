``` java
import java.util.Scanner;

public class EvenSum {
	
	static Scanner myScanner;
	
	static int getInput() {
		return myScanner.nextInt();
	}
	public static void main(String[] arg) {
		myScanner = new Scanner(System.in);
		int sum = 0;
		
		while(true) {
			int inputValue = getInput();
			if (inputValue < 0) break;
			if (inputValue%2 == 1) continue;
			sum += inputValue;			
		}
		System.out.println(sum);
		myScanner.close();
	}
}

```
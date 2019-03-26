``` java
import java.util.Scanner;

public class AvgWBreak {
	
	static Scanner myScanner;
	
	static float getInput() {
		return myScanner.nextFloat();
	}
	public static void main(String[] arg) {
		myScanner = new Scanner(System.in);
		float sum = 0.0f;
		int nNumbers = 0;
		
		while(true) {
			float inputValue = getInput();
			if (inputValue < 0.0) break;
			sum += inputValue;
			nNumbers ++;
		}
		float avg = sum / ((float)nNumbers);
		System.out.println(avg);
		myScanner.close();
	}
}

```
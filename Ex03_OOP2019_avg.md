``` java
import java.util.Scanner;

public class Average {
	
	static Scanner myScanner;
	
	static float getInput() {
		return myScanner.nextFloat();
	}
	public static void main(String[] arg) {
		myScanner = new Scanner(System.in);
		float sum = 0.0f;
		int nNumbers = 0;
		boolean bFinished = false;
		while(!bFinished) {
			float inputValue = getInput();
			if (inputValue >= 0.0) {
				sum += inputValue;
				nNumbers ++;
			}
			else {
				bFinished = true;
			}			
		}
		float avg = sum / ((float)nNumbers);
		System.out.println(avg);
		myScanner.close();
	}
}

```
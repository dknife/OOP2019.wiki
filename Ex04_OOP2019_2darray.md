``` java

// 10 11 12 
// 20 21 22 23
// 30 31 32 33 34
// 40 41

public class Array2D {
	public static void main(String[] argv) {
		// 배열 선언과 생성
		int arr[][];
		arr = new int[4][];
		arr[0] = new int[3];
		arr[1] = new int[4];
		arr[2] = new int[5];
		arr[3] = new int[2];
			
		// 배열 값 설정
		for(int i=0; i<arr.length; i++) {
			for(int j=0; j<arr[i].length; j++) {
				arr[i][j] = 10*(i+1) + j;
			}
		}
		// 배열 출력
		for(int[] a: arr) {
			for(int e: a) {
				System.out.print(e+" ");
			}
			System.out.println("");
		}
	}
}

```
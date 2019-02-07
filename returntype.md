
public class returntype {
	public void test() {
System.out.println("hello");
	}

	public int test1() {
		return 3;
	}

	public double test2() {
		return 3.99;
	}

	public boolean test4() {
		return false;
	}

	public char test5() {
		return 'a';
	}

	public String test6() {
		return "Shit";
	}

	public returntype test7() {
		return new returntype();
	}

	public int[] test8() {
		return new int[7];
	}

	public static void main(String[] args) {
		returntype s = new returntype();
		s.test();
		System.out.println(s.test1());
		System.out.println(s.test2());

	}

}

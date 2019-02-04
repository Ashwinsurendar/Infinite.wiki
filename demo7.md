
public class demo7 extends demo6 {
	
	demo7()
	{
		System.out.println("testdefaultr");
	}
	//public class demo7 {
	public static void main(String[] args) {
		
//		demo6 obj=new demo6();
//		obj.display();
//		obj.disq();
//		obj.sum();
//		obj.url();
		
demo7 obj1=new demo7();
obj1.display();//override from demo6
obj1.disq();

	
		
	}

	void display() {
		System.out.println("ttttt");
	}

void test(int a, int b) {
	
	int c=a+b;
	
	
}
void test(String test) {
	System.out.println(test);
}

}


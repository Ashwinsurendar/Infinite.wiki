public class method{
		 public static void main(String[] args) {
			 method obj=new method();
		 		obj.add(45, 59);
		 		obj.diff(91, 107);
		 		method.multiply(5, 3);
		 }
		 public void add(int a,int b) {
			 int c=a+b;
			 System.out.println("Sum of the given numbers are "+c);
		 }
		 public void diff(int a,int b) {
			 int c=b-a;
			 System.out.println("Difference of the given numbers are "+c);
		 }
		 public static void multiply(int a,int b) {
			 int c=a*b;
			 System.out.println("Multiplication of the given numbers are "+c);
			 
		 }
}


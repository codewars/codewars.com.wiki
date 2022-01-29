public class ProdFib { // must be public for codewars	
	
	public static long[] productFib(long prod) {
        // your code
        for(int i = 1; i < 10000 ; i++){

            
            long a = fib(i);
            long b = fib(i+1);
          
            if(prod <= a * b){
                return new long[]{a , b , a*b==prod?1:0 };
            }

        }
        return null;
    }

    public static long fib(long l){

        if(l<=1)return l;
        return fib(l-1) + fib(l-2);

    }
}
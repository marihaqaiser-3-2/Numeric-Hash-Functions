public class HashFunctions {
static int division(int k, int m) {
return k % m;
}
static int midSquare(int k) {
int sq = k * k;
String s = String.valueOf(sq);
int start = (s.length() - 2) / 2;
return Integer.parseInt(s.substring(start, start + 2));
}
static int folding(long k, int r) {
String s = String.valueOf(k);
int sum = 0;
for (int i = 0; i < s.length(); i += r) {
int end = Math.min(i + r, s.length());
sum += Integer.parseInt(s.substring(i, end));
}
int mod = (int) Math.pow(10, r);
return sum % mod;
}
static int multiplication(int k, int m) {
double A = 0.618;
double product = k * A;
double fraction = product - Math.floor(product);
return (int) Math.floor(m * fraction + 1e-9);
}
static int digitExtraction(long k, int[] positions) {
String s = String.valueOf(k);
String picked = "";
for (int p : positions) picked += s.charAt(p - 1);
return Integer.parseInt(picked);
}
public static void main(String[] args) {
System.out.println("--- Division (m = 7) ---");
int[] keys = {50, 64, 23, 90};
for (int k : keys) System.out.println(k + " -> " + division(k, 7));
System.out.println("--- Mid-square ---");
System.out.println("123 -> " + midSquare(123));
System.out.println("456 -> " + midSquare(456));
System.out.println("--- Hash Table ---");
int[] tableKeys = {25, 48, 73, 106};
System.out.println("Key | Division | Mid-square | Multiplication");
for (int k : tableKeys) {
System.out.println(k + " | " + division(k, 13) + " | " + midSquare(k) + " | " + multiplication(k, 10));
}}}

Welcome to the fish wiki!
```
支持2~64进制的2个数据相加。
0~9 表示十进制数字0到9，A~Z表示十进制数字10到35，a~z表示十进制数字36到61，#表示十进制数字62，@表示十进制数字63，“.”表示小数点
输入格式：
xxx yyy zzz
xxx: 十进制数字，表示后面2个数字是多少进制
yyy和zzz：数字1和2， 长度小于10。 可能有小数，小数点后数字最多5位。

输出结果：
1）无需考虑输入格式错误，比如字符不在对应进制中。
2）输出2个数字对应进制的和
3)  小数最多保留5位，末尾0舍掉。

示例 1:
输入：10    123.499 456.001
输出：579.5

示例 2:
输入：64 1@cn.1
输出：
```
```java
public class Main {

    private static final boolean DEBUG = false;

    private void printLog(String log) {
        if (DEBUG) {
            System.out.println(log);
        }
    }

    String add(int multiary, String first, String second) {
        printLog(first + " + "  + second + " for " + multiary);
        return "";
    }

    public static void main(String[] args) {
        Scanner scanner = new Scanner(System.in);
        int multiary = scanner.nextInt();
        String numberFirst = scanner.next();
        String numberSecond = scanner.next();
        System.out.println(new Main().add(multiary, numberFirst, numberSecond));
    }

```
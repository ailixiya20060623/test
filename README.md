# test
#include <stdio.h>
#include <math.h>

/*
  在终端打印爱心形状
  编译：gcc heart.c -o heart -lm
  运行：./heart
*/

int main(void) {
    // 控制输出分辨率，值越小图形越精细但要宽度越大
    double y_step = 0.1;
    double x_step = 0.05;

    for (double y = 1.5; y > -1.5; y -= y_step) {
        for (double x = -1.5; x < 1.5; x += x_step) {
            double a = x * x + y * y - 1.0;
            // 心形方程：(x^2 + y^2 - 1)^3 - x^2 * y^3 <= 0
            if (a * a * a - x * x * y * y * y <= 0.0) {
                // 可替换为其他字符，如'❤'或'#'
                putchar('*');
            } else {
                putchar(' ');
            }
        }
        putchar('\n');
    }

    return 0;
}

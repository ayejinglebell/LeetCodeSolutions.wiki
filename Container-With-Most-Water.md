## Question:

Given n non-negative integers a1, a2, ..., an , where each represents a point at coordinate (i, ai). n vertical lines are drawn such that the two endpoints of line i is at (i, ai) and (i, 0). Find two lines, which together with x-axis forms a container, such that the container contains the most water.

![The above vertical lines are represented by array [1,8,6,2,5,4,8,3,7]. In this case, the max area of water (blue section) the container can contain is 49.](https://s3-lc-upload.s3.amazonaws.com/uploads/2018/07/17/question_11.jpg)

The above vertical lines are represented by array [1,8,6,2,5,4,8,3,7]. In this case, the max area of water (blue section) the container can contain is 49.

## Solution:

Explanation:

The intuition behind this approach is that the area formed between the lines will always be limited by the height of the shorter line and hence we take **std::min(height[l],height[r])**. Further, the farther the lines, the more will be the area obtained.

We take two pointers **l** and **r**, one at the beginning and one at the end of the array constituting the length of the lines. Futher, we maintain a variable **max_area** to store the maximum area obtained till now. At every step, we find out the area formed between them, update **max_area** and move the pointer pointing to the shorter line towards the other end by one step using the **if** conditions where if **l** is shorter we move to right and if **r** is shorter we move to left.
Hence by using the loop of **while(l<r)** we are getting _**O(n)**_ complexity.



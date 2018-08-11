```
int left = 0;
int right = n;
while (left + 1 < right) { // this could be over flow
    // since left + 1 < right, mid is always different from left and right. 
    //In other words, we are able to shrink the range.
    int mid = left + (right - left) / 2; 
    if (mid is target) {
        return mid; // return asap in case `left + 1 < right` overflow
    } else if ()..


    // Pay attention to left and right boundaries. it might happen that both left and right are not the target. ex. we need append something to the end

}

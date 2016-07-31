```
#include <iostream>
#include <vector>
#include <algorithm>
using namespace std;

int partition(vector<int>& a, int low, int high) {
    int i = low;
    int j = high + 1;
    while (true) {
        while (a[++i] <= a[low]) {
            if (i == high) {
                break;
            }
        }
        while (a[--j] >= a[low]) {
            if(j == low){
                break;
            }
        }
        if (i >= j) {
            break;
        }
        swap(a[i], a[j]);
    }
    swap(a[low], a[j]);
    return j;
}

int partition_t(vector<int>& a, int low, int high) {
  //a[high] is pivot
  //find elements smaller than pivot, swap to left side  
    int i = low - 1;
    for (int j = low; j < high; j++) {
        if (a[j] < a[high]) {
            i++;
            swap(a[i], a[j]); // a[0]...a[i] are less than pivot
        }
    }
    swap(a[i + 1], a[high]);
    return i + 1;
}
 
// find kth smallest element 
// change partition strategy or k=a.size()-k+1 when finding kth greatest element
int quickSelect(vector<int>& a, int k) {
    int low = 0;
    int high = a.size() - 1;
    while (low < high) {
        int p = partition(a, low, high);
        if (p < k - 1) {
            low = p + 1;
        }
        else if (p > k - 1) {
            high = p - 1;
        }
        else { // p == k - 1
            return a[p];
        }
    }
    return a[k - 1];
}

void qs_helper(vector<int>& a, int low, int high) {
    if (low >= high) {
        return;
    }
    int p = partition(a, low, high);
    qs_helper(a, low, p);
    qs_helper(a, p + 1, high);
}

void quickSort(vector<int>& a) {
    int sz = a.size();
    if (sz <= 1) {
        return;
    }
    qs_helper(a, 0, sz - 1);
}

int main(){
    vector<int> a{7, 8, 30, 4, 5, 8, 19};
    cout << quickSelect(a, 7) << endl;
    return 0;
}
```
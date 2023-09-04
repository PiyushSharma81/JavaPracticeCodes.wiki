[Welcome to the JavaPracticeCodes wiki!](https://github.com/PiyushSharma81/JavaPracticeCodes/wiki)

package com.oops;
import java.util.Arrays;
public class SelectionSorting {
    public static void main(String[] args) {
        int [] Arr = {45,34,67,23,12,65};
        for (int i = 0; i <Arr.length ; i++) {
            int start = 0 , end = Arr.length-1-i;
            int MaxIndex = getMaxVal(Arr,end);
            swap(Arr,MaxIndex,end);
        }

        System.out.println(Arrays.toString(Arr));
    }
    private static int getMaxVal(int[] arr,int end) {
        int max = 0;
        for (int i = 0; i <=end ; i++) {
            if (arr[i] > arr[max]){
                max= i;
            }
        }

        return max;
    }
    public static void swap(int []arr ,int first , int second) {
        int temp = arr[first];
        arr[first] = arr[second];
        arr[second] = temp;
    }

}


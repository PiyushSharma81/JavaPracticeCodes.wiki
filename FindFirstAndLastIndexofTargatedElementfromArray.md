




package com.oops;

public class FirstAndlastIndex {
    public static void main(String[] args) {
        int [] Arr = {2,3,3,3,3,3,3,4,5,9,8};
        int Target = 3;
//        index -> first = 1 and last = 6
        int FirstIndex = firstIndex(Arr,Target);
        int LastIndex = LastIndex(Arr,Target);
        System.out.println(FirstIndex);
        System.out.println(LastIndex);
    }

    static int firstIndex(int[] Arr, int Target) {
        int start =0 , end = Arr.length-1;
        while (start<=end){
            int mid = start + (end - start)/2;
            if (Arr[mid] == Target && (Arr[mid] > Arr[mid-1] || Arr[mid] == Arr[0])){
                return mid;
            } else if (Arr[mid]<Target) {
                start = mid+1;
            } else {
                end = mid -1;
            }
        }
        return -1;
    }

    static int LastIndex(int[] Arr, int Target) {
        int start =0 , end = Arr.length-1;
        while (start<=end){
            int mid = start + (end - start)/2;
            if (Arr[mid] == Target && (Arr[mid] < Arr[mid+1] || Arr[mid] == Arr.length-1)){
                return mid;
            } else if (Arr[mid]>Target) {
                end = mid -1;
            } else{
                start = mid + 1;
            }
        }
        return -1;
    }



}


















package com.oops;

public class FirstAndlastIndex {
    public static void main(String[] args) {
        int [] Arr = {2,3,3,3,3,3,3,4,5,9,8};
        int Target = 3;
//        index -> first = 1 and last = 6
        int FirstIndex = firstIndex(Arr,Target);
        int LastIndex = LastIndex(Arr,Target);
        System.out.println(FirstIndex);
        System.out.println(LastIndex);
    }
    static int firstIndex(int[] Arr, int Target) {
        int start =0 , end = Arr.length-1;
        while (start<=end){
            int mid = start + (end - start)/2;
            if (Arr[mid] == Target && (Arr[mid] > Arr[mid-1] || Arr[mid] == Arr[0])){
                return mid;
            } else if (Arr[mid]<Target) {
                start = mid+1;
            } else {
                end = mid -1;
            }
        }
        return -1;
    }
    static int LastIndex(int[] Arr, int Target) {
        int start =0 , end = Arr.length-1;
        while (start<=end){
            int mid = start + (end - start)/2;
            if (Arr[mid] == Target && (Arr[mid] < Arr[mid+1] || Arr[mid] == Arr.length-1)){
                return mid;
            } else if (Arr[mid]>Target) {
                end = mid -1;
            } else{
                start = mid + 1;
            }
        }
        return -1;
    }



}

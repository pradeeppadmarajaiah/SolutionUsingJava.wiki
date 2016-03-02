For 
 Example 1 : Array has numbers 0,1,3. Missing number is 2
 Example 2 : Array has numbers 0,1,2,3. Missing number is 4
 Example 3 : Array has numbers 1,2,3. Missing number is 0

**_package com.bitiknow.algo;_**

**_import java.util.ArrayList;_**
**_import java.util.Arrays;_**
**_import java.util.List;_**

**_/**_**
 **_* _**
 **_* _**
 **_* @author pradeep_**
 **_* _**
 **_*         Answer : SumOfAllNumbers-SumOfPresentNumbers=Missing Number;_**
 **_* _**
 **_*         To GET SumOfAllNumbers : Get the highest number (N) by checking the_**
 **_*         length. and use the formula (N*(N+1))/2_**
 **_* _**
 **_*         To GET SumOfPresentNumbers: iterate and add it_**
 **_* _**
 **_* _**
 **_*/_**
**_public class FindMissingNumber {_**

	**_/**_**
	 **_* Before Java 8_**
	 **_* _**
	 **_* @param numbers_**
	 **_* @return_**
	 **_*/_**
	**_public static int missingNumber(List<Integer> numbers) {_**
		**_int sumOfPresentNumbers = 0;_**
		**_for (Integer integer : numbers) {_**
			**_sumOfPresentNumbers = sumOfPresentNumbers + integer;_**
		**_}_**
		**_int n = numbers.size();_**
		**_int sumOfAllNumbers = (n * (n + 1)) / 2;_**
		**_return sumOfAllNumbers - sumOfPresentNumbers;_**
	**_}_**

	**_/**_**
	 **_* Using Java 8 . mapToInt & sum using streams._**
	 **_* _**
	 **_* @param numbers_**
	 **_* @return_**
	 **_*/_**
	**_public static int missingNumberJava8(List<Integer> numbers) {_**
		**_int sumOfPresentNumbers = numbers.stream().mapToInt(i -> i).sum();_**
		**_int n = numbers.size();_**
		**_int sumOfAllNumbers = (n * (n + 1)) / 2;_**
		**_return sumOfAllNumbers - sumOfPresentNumbers;_**
	**_}_**

	**_public static void main(String[] args) {_**
		**_List<Integer> list = new ArrayList<>();_**
		**_list = Arrays.asList(0, 1, 2, 4);_**
		**_System.out.println("Missing number is :  " + missingNumber(list));_**

		**_System.out.println("Missing number using Java 8 is : " + missingNumberJava8(list));_**
	**_}_**

**_}_**

 

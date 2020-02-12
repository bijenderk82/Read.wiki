1. Write a function solution that, given a string S of N lowercase English letters, returns a string with no instances of three identical consecutive letters, obtained from S by deleting the minimum possible number of letters.

		Examples:
		Given S = “eedaaad” , the function should return “eedaad” . One occurrence of letter a is deleted.
		Given S = “xxxtxxx” , the function should return “xxtxx” . Note that letter x can occur more than three times in 			 
        the returned string, if the occurrences are not consecutive.
		Given S = “uuuuxaaaaxuuu” , the function should return “uuxaaxuu”.
		Write an efficient algorithm for the following assumptions:
		N is an integer within the range [1..200,000]
		string S consists only of lowercase letters (a-z)

2. Write a function solution that, given an array A consisting of N integers, returns the maximum sum of two numbers whose digits add up to an equal sum. If there are no two numbers whose digits have an equal sum, the function should return -1.

		Examples:
		Given A = [51, 71, 17, 42], the function should return 93. There are two pairs of numbers whose digits add up to 
        an 		 
	    equal sum: (51, 42) and (17, 71). The first pair sums up to 93.
		Given A = [42, 33, 60], the function should return 102. The digits of all the numbers in A add up to the same sum, 
        and 
	    choosing to add 42 and 60 gives the result 102.
		Given A = [51, 32, 43], the function should return -1, since all numbers in A have digits that add up to 
        different, 
	    unique sums.
		Write an efficient algorithm for the following assumptions:
		N is an integer within the range [1..200,000]
		each element of array A is an integer within the range [1..1,000,000,000]
		You are given a string S consisting of N letters ‘a’ and/or ‘b’. In one move, you can swap one letter for the 
        other 
	    (‘a’ for ‘b’ or ‘b’ for ‘a’).

3. Write a function solution that, given such a string S, returns the minimum number of moves required to obtain a string containing no instances of three identical consecutive letters.

		Examples:
		Given S = “baaaaa” , the function should return 1. The string without three identical consecutive letters which 						 
        can be 
	    obtained in one move is “baabaa”.
		Give S = “baaabbaabbba” , the function should return 2. There are four valid strings obtainable in two moves: for 
	    example, “bbaabbaabbaa” .
		Given S = “baabab” , the function should return 0.

4. Write a function, FindIntersection, that reads an array of strings which will contain two elements: the first element will represent a list of comma-separated numbers sorted in ascending order, the second element will represent a second list of comma-separated numbers (also sorted). Your goal is to return a string of numbers that occur in both elements of the input array in sorted order. If there is no intersection, return the string “false”.

		  For example: if the input array is [“1, 3, 4, 7, 15”, “1, 2, 4, 15, 21”] the output string should be “1, 4, 15” 
	      because those numbers appear in both strings (they are the common elements). The array given will not be empty, 
          and each string inside the array will be of numbers sorted in ascending order and may contain negative numbers

5. Takes a string as input and return the count of each character in the string
              
			// Takes a string as input and return the count of each character in the string
			
			 SOLUTION 1
			 function characterCount(str) {
			    let result = {};
			    for(let i=0;i<= str.length -1; i++) {
			       let val = str[i].toLowerCase();
			    //   if(result.hasOwnProperty(val)) {
			             result[val]++;
			//         } else {
			//             result[val] = 1;
			//         }
			        if(/[a-z0-9]/.test(val)) {
			           result.hasOwnProperty(val)? result[val]++ : result[val] = 1;
			        }
			     }
			     console.log(result);
			}
			

			// SOLUTION 2
			
			function isAlphanumeric(char) {
			    var code = char.charCodeAt(0);
			    if(!(code > 47 && code < 58) && //numeric (0-9)
			       !(code > 64 && code < 91) && // upper alpha (A_Z)
			       !(code > 96 && code < 123)
			    ) {
			        return false;
			    }
			    return true;
			}
			
			
			// SOLUTION 3 better solution
			function characterCount(str) {
			    let result = {};
			    for(let char of str) {
			        char = char.toLowerCase();
			//         if(/[a-z0-9]/.test(char)) { // for more performance replace regular expression with escaii code
			           if(isAlphanumeric(char)) {
			//             result.hasOwnProperty(val)? result[val]++ : result[val] = 1;
			                result[char] = ++result[char] || 1;
			        }
			    }
			
			
			    console.log(result);
			}
			
			characterCount("This is the capitalone number 87349578");
			
			// performance comparison between regular expression and regex for alphanumeric is here: https://jsperf.com/alphanumeric-charcode-vs-regexp


6. Write a function called SAME, which accepts 2 arrays. The function returns true if the value in the array has its corresponding value squared in second array. The frequency of the arrays must be the same

        Example          
		SAME([1,3,2],[1,9,4])    // true
		SAME([1,2,3], [1,9]).    // false
		SAME([1,2,1],[4,4,1]).   // false (Must be same frequency)

		function SAME(arr1, arr2) {
		    if(arr1.length !== arr2.length) {
		        return false;
		    }
		    for (let i=0; i< arr1.length; i++){
		        let currentIndex = arr2.indexOf(arr1[i]**2);
		        if ( currentIndex === -1){
		            return false;
		        } else {
		            arr2.splice(currentIndex, 1);
		        }
		    }
		    return true;
		}

7. Anagrams: 
Given two strings, write a function to determine if the first string is anagram of the first. An anagram is a string, word, phrase or name formed by rearranging the letters of another. Such as CINEMA formed from ICEMAN


		function ValidAnagram(str1, str2) {
		 if(str1.length !== str2.length) {
		        return false;
		    }
		    for (let char of str1){
		        let currentIndex = str2.indexOf(char);
		        if ( currentIndex === -1){
		            return false;
		        } else {
		            str2 = str2.replace(char,'');
		        }
		    }
		    return true;   
		}
		console.log(ValidAnagram('rat', 'car')); // false
		console.log(ValidAnagram('cinema', 'iceman'));  //true

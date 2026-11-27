# String-Assignment
[FirstNonRepeatedChar.java](https://github.com/user-attachments/files/35530234/FirstNonRepeatedChar.java)
package com.java.basics;

public class FirstNonRepeatedChar {
    public static void main(String[] args) {
        String input = "swiss";
        boolean found = false;

        for (int i = 0; i < input.length(); i++) {
            char current = input.charAt(i);
            int count = 0;

            for (int j = 0; j < input.length(); j++) {
                if (input.charAt(j) == current) {
                    count++;
                }
            }

            if (count == 1) {
                System.out.println(current);
                found = true;
                break;
            }
        }

        if (!found) {
            System.out.println("No non-repeated character found.");
        }
    }
}

[RemoveDuplicateChars.java](https://github.com/user-attachments/files/35530263/RemoveDuplicateChars.java)

package com.java.basics;

public class RemoveDuplicateChars {
    public static void main(String[] args) {
        String input = "programming";
        StringBuilder result = new StringBuilder();

        for (int i = 0; i < input.length(); i++) {
            char current = input.charAt(i);
            boolean isDuplicate = false;

            for (int j = 0; j < result.length(); j++) {
                if (result.charAt(j) == current) {
                    isDuplicate = true;
                    break;
                }
            }

            if (!isDuplicate) {
                result.append(current);
            }
        }

        System.out.println(result.toString());
    }
}

[AnagramCheck.java](https://github.com/user-attachments/files/35530294/AnagramCheck.java)

package com.java.basics;

public class AnagramCheck {
    public static void main(String[] args) {
        String str1 = "listen";
        String str2 = "silent";

        if (str1.length() != str2.length()) {
            System.out.println("Not Anagram");
            return;
        }

        char[] arr1 = str1.toLowerCase().toCharArray();
        char[] arr2 = str2.toLowerCase().toCharArray();
        int n = arr1.length;

        
        for (int i = 0; i < n - 1; i++) {
            for (int j = 0; j < n - 1 - i; j++) {
                if (arr1[j] > arr1[j + 1]) {
                    char temp = arr1[j];
                    arr1[j] = arr1[j + 1];
                    arr1[j + 1] = temp;
                }
            }
        }

        
        for (int i = 0; i < n - 1; i++) {
            for (int j = 0; j < n - 1 - i; j++) {
                if (arr2[j] > arr2[j + 1]) {
                    char temp = arr2[j];
                    arr2[j] = arr2[j + 1];
                    arr2[j + 1] = temp;
                }
            }
        }

      
        boolean isAnagram = true;
        for (int i = 0; i < n; i++) {
            if (arr1[i] != arr2[i]) {
                isAnagram = false;
                break;
            }
        }

        if (isAnagram) {
            System.out.println("Anagram");
        } else {
            System.out.println("Not Anagram");
        }
    }
}

[ReverseEachWord.java](https://github.com/user-attachments/files/35530363/ReverseEachWord.java)

package com.java.basics;

public class ReverseEachWord {
    public static void main(String[] args) {
        String sentence = "Java is easy";
        int wordStart = 0;

        for (int i = 0; i <= sentence.length(); i++) {
            if (i == sentence.length() || sentence.charAt(i) == ' ') {
                for (int j = i - 1; j >= wordStart; j--) {
                    System.out.print(sentence.charAt(j));
                }

                if (i < sentence.length()) {
                    System.out.print(" ");
                }

                wordStart = i + 1;
            }
        }
        System.out.println();
    }
}



[SecondMostRepeatedChar.java](https://github.com/user-attachments/files/35530383/SecondMostRepeatedChar.java)


package com.java.basics;

public class SecondMostRepeatedChar {
    public static void main(String[] args) {
        String input = "aabbcccdddd";
        int len = input.length();
        int[] freq = new int[len];

        for (int i = 0; i < len; i++) {
            int count = 0;
            for (int j = 0; j < len; j++) {
                if (input.charAt(i) == input.charAt(j)) {
                    count++;
                }
            }
            freq[i] = count;
        }

        int maxFreq = 0;
        for (int i = 0; i < len; i++) {
            if (freq[i] > maxFreq) {
                maxFreq = freq[i];
            }
        }

        int secondMaxFreq = 0;
        int secondIndex = 0;
        boolean found = false;

        for (int i = 0; i < len; i++) {
            if (freq[i] < maxFreq && freq[i] > secondMaxFreq) {
                secondMaxFreq = freq[i];
                secondIndex = i;
                found = true;
            }
        }

        if (found) {
            System.out.println(input.charAt(secondIndex) + " (frequency: " + secondMaxFreq + ")");
        } else {
            System.out.println("No second most repeated character found.");
        }
    }
}


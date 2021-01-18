## 제목
여기는 본문

*리스트 1
*리스트 2

> 여기는 인용문 입니다.

```
package programmers_step1ans;

import java.util.Arrays;

public class Solution {
	public String solution(String[] participant, String[] completion) {
        String answer = "";
        String temp = "";
        
        Arrays.sort(participant);
        Arrays.sort(completion);
        
        int i = 0;
        
        while(i < completion.length){
            if(!completion[i].equals(participant[i])){
                temp = participant[i];
                break;
            }else{
                i++;
            }
        }
        
        if(!temp.equals("")){
            answer = temp;
        }else{
            answer = participant[participant.length-1];
        }
        
        return answer;
    }
}
```
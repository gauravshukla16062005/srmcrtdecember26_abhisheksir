# srmcrtdecember26_abhisheksir
JavaDev

217:
class Solution {
    public boolean containsDuplicate(int[] nums) {

        Arrays.sort(nums);

        for(int i=1; i<nums.length; i++){
            if(nums[i]==nums[i-1]){
                return true;
            }
        }
        return false;
        
    }


    or


    Set<Integer> hashset=new HashSet<>();
        for(int i=0; i<nums.length; i++){
            if(!hashset.add(nums[i])){
                return true;
            }
        }
        return false;



        
}





The getF1 function traverses each node in sys, trying to find a match within the gold array. These "true positive" matches are counted and used to determine the F1 score.   
   
F1 score: (precision * recall)/(precision + recall)   Where   
**precision** is True_Positive_Count/Total_Positive   and   
**recall** is True_Positive_Count/Total_Possible_True_Positive   
   
```
public void getF1(NERNode[] gold, NERNode[] sys)
{
    double t_pos = 0;
    boolean[] found = new boolean[gold.length];
    Arrays.fill(found, false);

//look at each sys node, if it has a match in gold then increase true pos count and remove that gold node from consideration, else nothing
    for(int i = 0; i < sys.length; i++)
        for(int j = 0; j < gold.length; j++)
            if(!found[j] && isExactMatch(sys[i], gold[j])
            {
                t_pos++;
                found[j] = true;
                break;
            }


//don't acutally have to detect false pos/neg, totals are given by number of elements in gold, sys
    double p = t_pos / double(sys.length);
    double r = t_pos / double(gold.length);
    double f1 = (p*r)/(p+r);

    return 2d * f1;
}
```
   
The above code leverages this utility function in order to determine whether two nodes are an exact match. However, this is not guaranteed to work. To actually make this perform correctly we would have to use the index of the index of the node in its original sentence. Otherwise two nodes with the same tag and word form could cause this function to give a false positive.   
```
public boolean isExactMatch(NERNode a, NERNode b)
{
    if(a.isNamedEntityTag(b.getNamedEntityTag()) && a.isWordForm(b.getWordForm()))
        return true;
    else
        return false;
//at least ensures that entity tag and word form are the same, not sure how to ensure they are the exact same tokens from the original sentence

}
```
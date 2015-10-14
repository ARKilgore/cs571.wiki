The getF1 function traverses each node in sys, trying to find a match within the gold array. These "true positive" matches are counted and used to determine the F1 score.   
   
F1 score: (precision * recall)/(precision + recall)   Where   
**precision** is True_Positive_Count/Total_Positive   and   
**recall** is True_Positive_Count/Total_Possible_True_Positive   
   
```
public void getF1(NERNode[] gold, NERNode[] sys)
{
    double t_pos = 0, f_pos = 0, f_neg = 0;

//look at each node, if nodes gold_i and sys_i match, increase count of true positive
//if they do not match, increment false negative if gold_i is tagged as a named entity, and increment false positive if sys_i is tagged as a named entity
    for(int i = 0; i < sys.length; i++)
        if(hasNamedEntity(gold[i])
        {
            if(hasNamedEntity(sys[i])
                if(sys[i].isNamedEntity( gold[i]))    t_pos++;
                else
                { 
                    f_pos++;
                    f_neg++;
                }
             else
                 f_neg++;
        }
        else if(hasNamedEntity(sys[i])    f_pos++;

    double p = t_pos / (t_pos + f_pos);
    double r = t_pos / (t_pos + f_neg);
    double f1 = (p*r)/(p+r);

    return 2d * f1;
}
```
   
The following is a utility function to more easily determine whether a node has been set with a named entity tag.

```
public boolean hasNamedEntity(NERNode a)
{
    if(a.getNamedEntityTag() != null)
        return true;
    else
        return false;
}

```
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

    return f1;
}

public boolean isExactMatch(NERNode a, NERNode b)
{
    if(a.isNamedEntityTag(b.getNamedEntityTag()) && a.isWordForm(b.getWordForm()))
        return true;
    else
        return false;
//at least ensures that entity tag and word form are the same, not sure how to ensure they are the exact same tokens from the original sentence

}
```
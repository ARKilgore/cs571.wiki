
    public List<NLPNode> getArgumentCandidateList(NLPNode[] nodes, int predicateID)
    {
        List<NLPNode> candidates = new ArrayList<>();
        List<NLPNode> dependents = null;
        NLPNode currNode = NLPNodes[predicateID];

        while(currNode != null)
        {
    	    dependents = currNode.getDependentList();

        	for(NLPNode dependent : dependents)
        	{
    	     	    if(dependent.getID() == predicateID)
    			    continue;
    		    else
    			    candidates.add(dependent);
    	        }  
    	
    	    if(currNode.getHead() == null && currNode.getID() != predicateID)
    		    candidates.add(currNode)

    	    currNode = currNode.getHead();
        }

        return candidates;
    }

# ARGevol workshop - 2025
## TwisstNTern

In this notebook we go through understanding and running of TwisstNTern with ARG data. 
We then explore simulation capabilities of TwisstNTern (twisstntern_simulate)


1. install TwisstNTern (will be done in advance)

### Loading data
In this tutorial we will be using data from snapdragon (Pal et al 2025), inferred with Relate.
You can choose your chromosome

In your terminal

1. install TwisstNTern (will be done in advance)

'''
conda activate twisstnterna
twisstntern -h
'''


try granilarity?
switch taxons


ls /Users/dshipilina/My\ Drive/ARGevol_workshop

twisstntern your_data.csv              # Direct command (recommended)

!!! gz problem

twisstntern /Users/dshipilina/My\ Drive/ARGevol_workshop/tsD.Chr4.AvePla.FrYe.newick.tsv.gz

gunzip /Users/dshipilina/My\ Drive/ARGevol_workshop/tsD.Chr4.AvePla.FrYe.newick.tsv.gz

tr '\t' ',' < tsD.Chr4.AvePla.FrYe.newick.tsv > tsD.Chr4.AvePla.FrYe.newick.csv  - takes a while


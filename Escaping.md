Proper escaping is necessary at Stage 2 and onward (or else it's not semantic data!).

With our format, this means that indented text needn't worry about escaping, but if CSV is used directly for multiline text (like in our semanticization of Table 4-3), CSV escaping must be respected.  This means that each actual double quote (") in the text must become two double quotes (""), a rule which is part of the definition of CSV, while smart quotes (“) or (”) must be left unchanged!

Bizarrely, the Table 4-3 contains all three double quote characters (normal, smart opening, smart closing) in the same row even! (Row D4) So our Stage 0,1,2 is a perfect example of how to do it correctly for [[Full Process]] that is in fact used on multiline text! :)
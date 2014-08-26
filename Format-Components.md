A fundamental goal of SCIFIO is to break down and encapsulate the various functions involved in "supporting" an imaging format. The intent is to lower the barrier for developers to understand and implement these required components.

The components that make up an image Format in SCIFIO are:
* [[Metadata|Format:Metadata]]
* [[Checker|Format:Checker]]
* [[Parser|Format:Parser]]
* [[Translator|Format:Translator]]
* [[Reader|Format:Reader]]
* [[Writer|Format:Writer]]
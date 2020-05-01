# Locus Filter（遺伝子座フィルター）
![](images/locus_filter.png)
## 概要
[Sample Sorter（サンプルソーター）](Sample-Sorter)にセットすることで、合致条件を設定できるアイテムです。

ゲノムの「どの位置に」「どの遺伝子が」あるかを調べ、存在すれば合致したとみなされます。
## GUI
![](images/gui_locus_filter.png)

手に持って、何もないところで右クリックするとGUIを開きます。
* 左のアイテムスロットは、合致条件の遺伝子のGene Sample（遺伝子サンプル）をセットします。
* 3つ並んだ数字は、左からChromosome Pair、Chromosome、Geneを表します。それぞれの数字の合致する場所に、セットしたGene Sampleと同じGeneが存在した場合に、「条件に合致した」とみなされます。
  + 例えば、数字が左から2、1、4だった場合、Chromosome Pair 2のChromosome 1の4番目のGeneがセットしたものと同じだったら、条件に合致しているとみなされます。
  + 数字が0だった場合は、その条件を不問とする（どこでもよい）とします。例えば、数字が左から0、2、3だった場合、いずれかのChromosome PairのChromosome 2の3番目にセットされたGeneが1つでもあれば、条件に合致しているとみなされます。
  + Chromosome Pair、Chromosome、Geneなどについては[こちら](About-Genetics)をご覧ください。
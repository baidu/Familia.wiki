Demo涵盖了主页提及的两大类应用———语义表示和语义匹配。同时附加一个查看主题模型内容的展示类demo。
## [语义表示](https://github.com/baidu/Familia/wiki/%E8%AF%AD%E4%B9%89%E8%A1%A8%E7%A4%BADemo%E4%BD%BF%E7%94%A8%E6%96%87%E6%A1%A3)

## [语义匹配](https://github.com/baidu/Familia/wiki/%E8%AF%AD%E4%B9%89%E5%8C%B9%E9%85%8DDemo%E4%BD%BF%E7%94%A8%E6%96%87%E6%A1%A3/_edit)


## 模型内容展现

### 主题内容查询

主题内容查询demo展示三个模型的主题词结果。

#### LDA和SentenceLDA的内容展现

    sh run_show_topic_demo.sh # 查询LDA与SentenceLDA模型的主题词demo

执行程序后，通过标准流方式输入主题id，程序会返回该主题下最重要的K个词，LDA模型内容展现的结果如下所示：

    请输入主题编号(0-1999): 105
    -----------------------------
    对话    0.189676
    合作    0.0805558
    中国    0.0276284
    磋商    0.0269797
    交流    0.021069
    联合    0.0208559
    国家    0.0183163
    讨论    0.0154165
    支持    0.0146714
    包括    0.014198

同理，SentenceLDA模型内容展现结果如下所示：

    请输入主题编号(0-1999): 105
    ------------------------------
    浙江    0.0300595
    浙江省  0.0290975
    宁波    0.0195277
    记者    0.0174735
    宁波市  0.0132504
    长春市  0.0123353
    街道    0.0107271
    吉林省  0.00954326
    金华    0.00772971
    公安局  0.00678163

其中，第一列表示LDA/SentenceLDA模型每个主题下的词，第二列的数值表示词在该主题下的重要程度。
可通过更改脚本中`--item_topic_table_path`来指定LDA/SentenceLDA模型，`--vocabulary_path`配置对应的词表，`--top_k`和`--num_topics`来配置展现结果数以及模型对应的主题数目。

    --vocabulary_path="./model/news/vocab_info.txt" --item_topic_table_path="./model/news/news_lda.model" --top_k=10 --num_topics=2000 # 选用新闻LDA主题模型，展现前10个结果

#### TWE模型的内容展现

    sh run_topic_word_demo.sh # 运行主题词查询的demo

执行程序后，通过标准流方式输入主题id，程序会返回每个主题下最重要的K个词, TWE模型内容展现的结果如下所示：

    请输入主题编号(0-10000):    105
    Embedding Result              Multinomial Result
    ------------------------------------------------
    对话                               对话
    磋商                               合作
    合作                               中国
    非方                               磋商
    探讨                               交流
    对话会议                           联合
    议题                               国家
    中方                               讨论
    对话会                             支持
    交流                               包括

其中，第一列为基于embedding的结果，第二列为基于多项分布的结果，均按照在主题中的重要程度从大到小的顺序排序。
可通过更改脚本中`--model_dir`和`--emb_file`的配置选择其他TWE模型，`--topic_words_file`配置主题模型的主题结果，如

    --model_dir="./model/news/" --emb_file="news_twe_lda.model" --topic_words_file="topic_words.lda.txt" # 选用新闻LDA主题模型训练得到TWE模型以及对应的主题展现结果

### 邻近词查询

    sh run_word_distance_demo.sh # 运行邻近词查询的demo

执行程序后，通过标准流方式进行输入，每行为一个词，程序会输出每个词的最邻近的K个词。如下所示：

    请输入词语:      篮球
    Word           Cosine distance
    ------------------------------
    足球              0.903682
    网球              0.842661
    羽毛球            0.836915
    足球比赛          0.809366
    五人制足球        0.799211
    美式足球          0.791207
    中国足球          0.788995
    乒乓球            0.788278
    五人制            0.784913
    足球新闻          0.783203

其中，每一行为一个词，数字表示该词与输入词的cosine距离，按照从大到小的顺序排序。可通过更改脚本中`--model_dir`配置选择其他模型，`--emb_file`配置选择对应的词向量模型文件，`--top_k`配置展现词的个数，如

    ./word_distance_demo --model_dir="./model/news" --emb_file="news_twe_lda.model" --top_k=20
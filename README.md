Customer Review Analysis and Business Recommendations: KC Inn, Kansas City, Missouri

1. Business Analyzed Description

The chosen business for this project is KC Inn hotel at 1600 NE Parvin Road, Kansas City, Missouri. The hotel is a place where visitors, families and business people can stay. All of the hotels rely on customer satisfaction, service standards and the hotel's reputation to attract and retain customers, and the same holds true for KC Inn.

This project aims to find out the factors that affect customer satisfaction and dissatisfaction and to analyse customer experiences. Internet reviews can be useful for learning about the various services that a hotel offers, such as the room cleanliness, the service, how the staff behave, the hotel's breakfast, facilities, prices, and booking policies. These reviews can help the business learn about what customers like and dislike about the business, which can help them make improvements.

This project leverages Google Maps customer reviews and several data analytics and natural language processing techniques. The following methods assist in transforming unstructured customer comments into useful information that is available to management for them to make better operational decisions.

2. The Review Dataset was described as follows:

In this project, the data has been downloaded from Google Maps with the Google Maps Reviews Scraper from Apify. 152 customer reviews downloaded. The information in the dataset includes the language information, written review comment, review date, and customer rating.

Of the 152 reviews, 117 included written comments, and the remaining reviews largely just included ratings without written comments. The language distribution consists of 111 English reviews, 6 Spanish reviews, 1 Chinese review and 1 Russian review. Since the models employed for natural language processing for the project were mostly designed for the English language, most of the text analytics were performed on the English language reviews.

The descriptive statistical analysis indicated that the mean customer rating about 3.28 out of 5, the median customer rating about 3.0. The rating distribution showed a more complex picture, however. Some 39.3% of customers rated the hotel 1-star and 41.9% rated it 5-star. That is, some 81% of the reviewers rated the lowest and the highest. Thus, the customer experiences seem to be divided and not so average.

The other interesting thing was the length of the reviews. The amount of words in the one-star reviews averaged around 137 words; and in the five-star reviews, it averaged about 40 words. This indicates that the dissatisfied customers were more inclined to write a detailed story about their experience.

The data can be used to gain general information regarding KC Inn from a customer's perspective. The number of reviews is fairly small, but sufficiently large to uncover patterns and areas of concern. However, results must be taken with a pinch of salt as all online reviewers may not be representative of all hotel guests.

3. The Analytical Process and Findings are summarized in the Executive Summary.The Executive Summary of the Analytical Process and Findings is provided.

Several analytical techniques were used throughout the project in Units 2-7. The stages captured various aspects of customer feedback from simple statistical analysis to more sophisticated natural language processing and artificial intelligence methods.

Data collection involves gathering data from a population.Data collection is the process of obtaining data from a population.

The first step was to gather customer reviews from Google Maps, which was done with the help of Apify. The data was imported into Google Colab, and then processed using Python and Pandas to clean and format the data. Descriptive statistics were then computed to analyze distribution of customer ratings, the average ratings, review length, and the frequency of customer feedback over time.

A Bag of Words technique was also used to determine the most common words in customer comments. This approach is based on the frequency of words, excluding punctuation, common words and converting the text to lowercase.

The results revealed that there is a polarization of customer rating distribution at KC Inn. The average rating was about 3.28, but there was a significant number of one star and five star ratings. The analysis also revealed that the negative reviews tend to be longer than the positive reviews.

The results indicate that the average score is not the only indicator of customer satisfaction and should not be used as the only indicator to guide management. Rather, it should look into their own experiences and why they felt negative or positive about them. The most common words can also be used to determine the elements of the hotel that are paid more attention by customers.

Named Entity Recognition

The second step was to perform Named Entity Recognition (NER) using the natural language processing (NLP) library, spaCy. NER extracts the meaningfully grouped important words and expressions from the customer reviews.

In this project, a set of custom categories were introduced to identify information related to hotels that may not be captured by a conventional language model. The categories that were used were: amenities, issues, competitors, booking websites, employees, and monetary references.

Initially, 615 entity mentions were identified from 102 reviews. Following manual screening and cleaning of irrelevant and/or incorrectly classified entities, 406 mentions were found. One hundred and nine English reviews were analysed after being cleaned and 87 reviews had at least one recognised entity.

The answers revealed that the front desk service, breakfast, showers, beds, towels and hot water were common topics of hotel service. Other recurring issues that were identified through the analysis were deposits, refunds, smoke, odors, broken facilities, and hot water.

An interesting discovery was the correlation of financial complaints and customer ratings. When it came to the average rating of the reviews including a mention of a refund, it was around 1.11 stars, and for reviews containing a mention of a deposit, it was around 1.14 stars. Reviews for breakfast were, on average, about 3.57 stars as compared to reviews for other activities.

The results of this study indicate that 2 policy areas, deposit and refund policies, are significant sources of dissatisfaction. Management should communicate more precisely regarding the deposit amounts, communicate better about the refund amounts, and set up a consistent procedure for dealing with customer financial concerns. The hotel should also continue to serve breakfast, as it has been noted as one of the most liked features of the hotel.

Sentiment Analysis with VADER.

The third step was to analyse the sentiment with VADER, a sentiment analysis tool that comes with the Python Natural Language Toolkit (NLTK) library. This technique analyzes the emotional content of the written customer reviews and determines the positive, negative, neutral and compound sentiment scores.

A total of 117 reviews with written comments were analysed. The overall sentiment was slightly positive with an average compound sentiment score of ~0.221. But the findings revealed significant differences in customer experiences as well.

Spearman correlation was used to determine the correlation between sentiment and numerical ratings. This correlation coefficient was 0.67, which is considered a high positive correlation between customer ratings and the emotional nature of their written reviews.

For instance, reviews with one star rated about -0.29, compared to five-star reviews, which had an average rating of +0.71 on compound sentiment score. This shows that the rating that people are giving are generally in more positive words.

But there were problems with the relationship. Some reviews had both positive and negative expressions. For instance, a customer may commend a staff member and at the same time gripe about the room and the service that the hotel provided.

This analysis illustrates how written customer comments should be used in conjunction with the numerical ratings. With KC Inn, sentiment analysis can enable management to pinpoint negative customer interactions and track customer satisfaction trends over time.

Topic Modeling

The fourth step was topic modeling based on Latent Dirichlet Allocation (LDA). The tool uses this method to detect themes in customer reviews by looking for clusters of words that tend to co-occur.

The analysis involved comparing two, three and four topics, and three topics were deemed the most useful to represent overall the dataset.

The first topic was predominantly about service and management issues such as hotel management, customer service, room conditions and hot water. There were 38 reviews that were the closest to this topic.

The second topic was addressing the overall customer experience and recommendations. It contained breakfast, staff, hotel experiences and recommendations, 39 of which were most relevant to this topic.

The third topic was clean, quiet, remodeled rooms at reasonable prices. There were fourty reviews that were most similar to this topic.

The project also looked at the 30% worst and best reviews. Every negative review selected (35) had negative sentiment words. Their primary grievances were rude management, customer service, broken facilities, Wi-Fi, hot water, smoke, bed bugs and deposit or refunds.

Meanwhile, the positive feedback often referred to the friendly staff, breakfast, clean and renovated rooms, fair pricing, and convenient location.

The results suggest that customer service and room conditions are key aspects that affect the overall hotel experience. It is important that management focuses on enhancing the interactions at the front desk, resolving maintenance problems and retain the good qualities of the hotel. Topic names are not necessarily precise, and should be used in conjunction with the original customer comments.

Text Summarizer using TextRank and Pegasus.

The fifth stage was the summarization of the text using TextRank and Pegasus. The techniques were used on a sample of 20 reviews (10 of the longest highest rated and 10 of the longest lowest rated).

The TextRank is an extractive summarization algorithm that extracts important sentences from the source review text. Pegasus is an abstractive summarization model, which provides shorter summaries in its own words.

The analysis revealed that the highest rated reviews had an average of 101 words, whereas the TextRank and Pegasus summaries of the reviews averaged 36 and 14 words respectively. In the case of the worst rated reviews, the average number of words in the original reviews was 371, while TextRank and Pegasus averaged 49 and 17 words, respectively.

Positive comments were often made about the friendly staff, customer service and clean and nice rooms. Negative reviews highlighted issues with the hotel management, room quality, deposits, and maintenance.

The primary advantage to this method is that it cuts back the time that it will take to check lengthy comments from customers. Managers can skim through lengthy reviews to easily see the key takeaways from customer comments. But generated summaries should still be reviewed against the original reviews to make sure that significant information has not been lost or misrepresented.

Retrieval-Augmented Generation (RAG)

The last step was Retrieval-Augmented Generation (RAG). This is done through the use of text embeddings, semantic search and a generative AI model.

This starts by using the customers' feedback to create numerical embeddings of what exactly they were saying. The manager asks a question and the system fetches the closest matching reviews to the queried question. The language model then proposes an answer based on the retrieved reviews as information source.

For instance, the notebook included questions related to comments from visitors regarding a staff member named Guadalupe, the comments from unhappy guests about deposits and the most common comment from guests who were having a good time.

The findings demonstrated that RAG could give helpful summaries of particular customer experiences. When someone asked for a review of Guadalupe, the system found some that spoke highly of her service and helpfulness. This data may be used to acknowledge staff who positively impact your customers.

However, the analysis also highlighted some key weaknesses. Given the following five retrieved reviews and four retrieved reviews, respectively, the AI indicated that it had received two complaints about deposits and four complaints about deposits. The 117 written reviews were analyzed based on the selected keywords, and eight reviews included the keyword deposits.

This happened because RAG only looks at a subset of relevant reviews, instead of all of them. Therefore it should be used to answer qualitative questions related to customers' words, and not in lieu of statistical analysis when the actual number of customers or numerical comparisons is needed.

For KC Inn, RAG should support the managers to investigate customer experiences more rapidly, and for statistical analysis, customers' complaints should be measured once a week or month, or as the business activity level dictates, as this is the main way to measure the frequency of complaints and monitor business performance.

4. Text Analytics coupled with Numerical Statistical Analysis

Text analytics and numerical statistical analysis are two of the most valuable aspects of this project. Both methods offer a more robust view of customer experiences than written feedback or customer ratings alone.

One such clear example is the Named Entity Recognition analysis. Hotel-related topics were found such as deposits, refunds, breakfast, front desk and room facilities through text analytics. Using statistical analysis, how these topics were linked to customer ratings was then looked at.

After cleaning, for instance, 14 mentions of deposit entity and 13 mentions of refund entity were identified. Examinations of the related ratings showed that an average of about 1.14 stars were earned by reviews that mentioned deposits, and an average of about 1.11 stars was earned by reviews that mentioned refunds. In contrast, the average ratings for breakfast related reviews were about 3.57.

The results indicate that financial policies and refund procedures are linked to notably bad customer experiences, breakfast, on the other hand, enjoys comparatively good feedback.

For instance, VADER sentiment analysis plus star ratings. The correlation between numerical ratings and sentiment in the written text was 0.67, indicating that the higher the numerical rating, the more positive the sentiment was in the written text.

For KC Inn, the advantages of these methods are great. Text analytics can be employed to uncover the specific topics that are being talked about, and statistical analysis can be used to gauge the relationship between the topics and satisfaction. This enables managers to identify which complaints are minor and which are related to other operational issues which could have a stronger connection with negative ratings.

The entity recognition and numerical ratings give the management more specific indications that deposits, refunds, and service issues should be addressed, for instance. Likewise the positive feedback concerning breakfast and helpful staff identifies services which should be continued.

Thus, mixing qualitative and quantitative analysis can make better business decisions and enable management to prioritise business improvements based on actual feedback from customers.

Conclusions and operational recommendations:

In conclusion, the study of KC Inn's Google Maps reviews reveals that the hotel possesses both strengths and areas for improvement. Reliability, friendliness, breakfast, clean and up-to-date rooms, reasonable rate and convenient location are appreciated by customers. But negative reviews frequently address issues with management behavior, front desk service, deposits and refunds, room maintenance, smoke, and hot water.

The top priority for operations is to enhance the deposit and refund process. The analysis revealed common complaints about deposits and refunds and such complaints were linked with very low customer ratings. Prior to booking, Management should make it clear what deposits are expected, and ensure that written information regarding the refund policy is given and that a consistent policy is followed for refunds. Staff must also be suitably trained to be able to deal with financial disagreements and to express these policies professionally.

Enhancing customer service, especially at the front desk and management level, is a key focus area. The reviews reveal how the behavior of employees can have a significant impact on the overall guest experience. KC Inn should regularly train its customers on customer service; have procedures in place to handle complaints; and should encourage staff to solve issues with respect. Management should acknowledge staff who are recognized by guests as having provided positive feedback, such as staff being named in positive reviews.

The maintenance and cleaning of the rooms should also be given more attention. A lack of consistent inspection and maintenance procedures is indicated by complaints of the hotel's hot water, smoke, foul odors, broken facilities, and bed bugs. Rooms should be inspected prior to guests arriving and housekeeping and maintenance staff should adhere to a housekeeping maintenance check list. If you have a pest related or serious cleanliness complaint it should be investigated immediately.

In addressing these issues, KC Inn should not compromise on services which customers appreciate. Breakfast is often praised in positive reviews, as are the helpful staff and clean rooms, as well as the prices. These strengths must be maintained by the management with regular service quality and employee appreciation.

Last but not least, regular monitoring of customers' feedback should be set up at the hotel. Customer sentiment analysis can track average rating scores, the number of ratings that are negative, and track changes in customer sentiment, while topic modeling can detect customer concerns that are repeated. Furthermore, when customer feedback is reviewed using text summarization and RAG, the AI-generated answers are also verified against the original feedback, which can help managers review customer feedback more efficiently.

The improvement should be measured by comparing the ratings from the customers, the percentage of customers who rate the establishment two stars or below, the percentage of customers who have complaint regarding deposits/rewards, maintenance complaints and any positive comments they make about the breakfast and customer service at KC Inn each quarter. Over time, the comparison of these indicators will help management see if there have been changes that have resulted in a better guest experience.

Finally, this project illustrates the use of data analytics and text analytics for real-world business decisions. The results indicate that KC Inn should pay more attention to the transparency of money, customer services, room maintenance, and enhance their positive services that they already have. Addressing customer needs and closely tracking feedback can help the hotel minimize guest dissatisfaction, enhance service quality, boost its online image, and foster customer loyalty.

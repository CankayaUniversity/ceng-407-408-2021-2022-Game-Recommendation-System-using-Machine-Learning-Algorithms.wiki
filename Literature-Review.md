# 1.Abstract
The game industry evolved so much that there are 10.000 games being released every year. With this, game users can’t even decide what’s in their taste. It gives customers a very overwhelming and lost feeling in these large, detailed choices of products. A solution to this relies on building such systems that search desired but not yet discovered games. Thus, the hunger in the market led to these kinds of programs. Especially in recent years, we are using recommendation systems without our knowledge in many places that we don't even realize anymore. These systems are in a very important place, without them we would be lost.
The aim of this project is to develop a system that can give game recommendations to people who are looking for games they may like based on the games they have liked before or the users that have similar history with the current user. The game is recommended to the current user based on the games that other users like. Within the scope of this project, we are conducting extensive research in machine learning, which is the application of artificial intelligence, in order to work more efficiently.
![img1](https://cdn.builtin.com/sites/www.builtin.com/files/styles/ckeditor_optimize/public/inline-images/national/Recommender%2520Function.png)
# 1.Öz
Oyun endüstrisi o kadar çok gelişti ki yılda 10.000’den fazla oyun çıkıyor.
Bununla beraber kullanıcılar artık kendi zevklerini bile karar veremiyor. Bu geniş, ayrıntılı ürün seçeneklerinde müşteriler adeta kayboluyor.
Buna bir çözüm olarak, istenen ancak henüz keşfedilmemiş oyunları arayan sistemleri oluşturmaya dayanır. Bu yüzden piyasadaki açlık bu tarz programlara sebep olmuştur. Günümüzde önerici sistemleri farkında olmadan hayatımızın her yerinde kullanıyoruz.Bu sistemler o kadar önemli bir noktadaki, onlar olmadan kayboluruz.
Bu projenin amacı, daha önce beğendiği oyunlardan veya mevcut kullanıcıyla benzer bir geçmişi olan kullanıcılardan yola çıkarak beğenebileceği oyunları arayan kişilere oyun tavsiyeleri verebilecek bir sistem geliştirmektir. Kullanıcıya, diğer kullanıcıların ilgi duyduğu ve sevdiği oyunlara göre bir oyun önerilir. Bu proje kapsamında daha verimli çalışabilmek için yapay zeka uygulaması olan makine öğrenmesi konusunda kapsamlı araştırmalar yapıyoruz.



# 2.Introduction
Recommendation systems are algorithms that aim to suggest relevant items to users (games, movies, text to read, products to buy, etc.).[1] Recommender systems are a crucial feature in our world, as users are often overwhelmed by choice and need help finding what they're looking for. Recommender systems use related items user chose and other users history to give a good recommendation. In this case, it is going to find many game users might like, by checking users with similar interests and tastes. Our goal is to make it as perfect as it can be. 
Recommender systems are one of the most used applications of machine learning technologies. Machine learning uses both user data and item data to build a sample dataset. By using this dataset, we train the methods we use to make a prediction. Machine learning algorithms in recommender systems are classified into three categories - content-based and collaborative filtering methods, but modern recommenders combine both approaches and this is called hybrid. 

![img1](https://cdn.builtin.com/sites/www.builtin.com/files/styles/ckeditor_optimize/public/inline-images/national/Recommender%2520Function.png)
[2]

Content-based Filtering
Content-based approaches use additional information about users such as age, gender, location, etc. When a game is chosen by the user, with information such as age and gender, we can recommend another user with similar information, the same game. Another model is using keywords of the game, such as its title, tags, description, etc. We can make many models using the informations we have about users. With these models, we can make new suggestions for a user. 

Collaborative Filtering 
Collaborative filtering is a technique used by recommendation systems. Collaborative filtering is a method of making predictions about the user's interests using the preferences made. For example, if users A and B have played a game and liked it, the system will also recommend the game that user A has played to user B.[3] 
Thus, the input to a collaborative filtering system will be all historical data of user interactions with target items. This data is typically stored in a matrix where the rows are the users, and the columns are the items.[4]
There are 2 types of Collaborative Filtering Systems:
## User-Based Collaborative Filtering
User-Based Collaborative Filtering is a technique used to predict games a user might like based on whether they are liked or disliked by other users of similar taste. [5]

## Item Based Collaborative Filtering
Item-item collaborative filtering is a type of recommendation method that suggests a similar product that the user previously liked. It was developed by Amazon in 1998 and plays a huge role in Amazon's success. [6]

![gif1](https://miro.medium.com/max/623/1*hQAQ8s0-mHefYH83uDanGA.gif)
[4]
 
## Hybrid Recommendation Systems
Hybrid approaches can be enforced in several ways, for illustration by making content-based filtering and collaborative filtering independently and combining them, or by combining approaches into a single model, etc.[7]

# 3.Similar Works

## Netflix’s Recommendation System
Netflix’s Recommendation System is one of the biggest successes in the history of recommender systems. It has 80% stream time. Netflix uses hybrid recommendation system. Also, one of Netflix's biggest feature is recommending by the thumbnail of a show. Which means that, if a person is into action or violent movie this person will be recommended more violent frames from the show.[8]

## Steam’s Recommendation System
Steam’s recommendation system is based on the user's history of chosen games. The idea of choosing this method is more like giving equal opportunities to the companies with less popularity. Steam is now the most used game store in the whole world. Because non-popular companies will have more chances to advertise their games.[9]

## IMDb’s Recommendation System
When we rate a TV show or movie on IMDb it recommends other shows or movies based on important details like cast, genre, sub-genre, plot and summary.

![img2](https://cdn.builtin.com/sites/www.builtin.com/files/styles/ckeditor_optimize/public/inline-images/national/recommendation-system-machine-learning-imdb.png)
[2]

As we can see above, I was recommended to rate Frozen Planet because I've watched David Attenborough’s wildlife documentary series. In this case, IMDb suggested this to me based on the cast of the series.

## Amazon’s Recommendation System
Item-item collaborative filtering, or item-based, or item-to-item, is a form of collaborative filtering for recommender system based on the similarity between items calculated using people's ratings of those items. Item-item collaborative filtering was invented and used by in 1998.[10]

## Python Libraries
A number of Python libraries are available that are specifically created for recommendation purposes. Here are the most popular ones:
Surprise: A Python scikit building and analyzing recommender systems.
Implicit: Fast Python Collaborative Filtering for Implicit Datasets.
LightFM: Python implementation of a number of popular recommendation algorithms for both implicit and explicit feedback.
pyspark.mlib.recommendation: Apache Spark’s Machine Learning API.[11]


# 4.Conclusion

Recommendation systems have a strong presence in our world. What is expected is to use them in a way that we can give users the best experience. Since we are dealing with user data, we need to use machine learning. By feeding sample data to model based methods we get the best predictions. Using the methods content-based, collaborative and hybrid, we suggest users the best suggestions, thus increasing their enjoyment to maximum. 


# 5.References
[1] Rocca, (2019, June 3). “Introduction to recommender systems”, https://towardsdatascience.com/introduction-to-recommender-systems-6c66cf15ada <br>
[2] Badreesh Shetty, (2019, July 24). “An In-Depth Guide to How Recommender Systems Work”, https://builtin.com/data-science/recommender-systems <br>
[3] Wikipedia: Collaborative filtering, (2021, Oct 29). https://en.wikipedia.org/wiki/Collaborative_filtering <br>
[4] George Seif, (2019, Sep). ”An Easy Introduction to Machine Learning Recommender Systems”, https://www.kdnuggets.com/2019/09/machine-learning-recommender-systems.html <br>
[5] Rachit Gupta, (2020, Jul 16). “User-Based Collaborative Filtering”, https://www.geeksforgeeks.org/user-based-collaborative-filtering/ <br>
[6] Gregory D. LindenJennifer A. JacobiEric A. Benson, "Collaborative recommendations using item-to-item similarity mappings", 1998 <br>
[7] Wikipedia: Recommender system, (2021, Sep 23). https://en.wikipedia.org/wiki/Recommender_system#cite_ref-65 <br>
[8] David Chong, (2020, Apr 30). “Deep Dive into Netflix’s Recommender System”, https://towardsdatascience.com/deep-dive-into-netflixs-recommender-system-341806ae3b48 <br>
[9] Adi Robertson, (2019, July 11). “Steam’s new Interactive Recommender is built for finding ‘hidden gems’.” https://www.theverge.com/2019/7/11/20690231/valve-steam-labs-interactive-recommender-game-recommendation-machine-learning-tool <br>
[10] Wikipedia: “Item-item collaborative filtering”, (2020, Dec 9). https://en.wikipedia.org/wiki/Item-item_collaborative_filtering <br>
[11] Parul Pandey, (2019, May 17). “Recommendation Systems in the Real world”, https://towardsdatascience.com/recommendation-systems-in-the-real-world-51e3948772f3 <br>

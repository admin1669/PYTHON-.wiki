import requests
from pyquery import PyQuery as pq
import pymongo
clien=pymongo.MongoClient(host='47.105.129.226')
db=clien.yangguangdiany
coll=db.latest
def pagee(page):
    url_html='http://www.ygdy8.com/html/gndy/dyzz/list_23_%s.html'%page
    headers={
        'User-Agent':'Mozilla/5.0 (Windows NT 10.0; WOW64) AppleWebKit/537.36 (KHTML, like Gecko) Chrome/58.0.3029.110 Safari/537.36 SE 2.X MetaSr 1.0'
    }
    sponse=requests.get(url_html,headers=headers)
    print(sponse.encoding)
    sponse.encoding='gbk'
    data=sponse.text
    doc=pq(data)
    test=doc('.ulink').items()
    for i in test:
        cute={
            '电视剧名字': i.text(),
            '下载地址':'http://www.ygdy8.com/'+i.attr('href')
        }
        print(cute)
        #coll.insert_one(cute)
for i  in range(1,50):
    pagee(i)
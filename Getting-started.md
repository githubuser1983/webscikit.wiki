To get started, git clone the repository and then:

1. python webserver.py
2. ./example_requests/curl_iris.sh to send an example request to the iris model
3. ./example_requests/curl_boston.sh to send an example request to the boston model
4. open http://localhost:8123/stats to see the stats of the requests and which models are actually loaded
5. ./example_requests/curl_load_irismodel2.sh to send an example request to load the irismodel2.pkl to the /iris2 url
6. open http://localhost:8123/stats to see if the irismodel2.pkl was loaded at /iris2 url
7. ./example_requests/test_boston.sh to see how much time a request needs (it sends 200 requests)
8. ./example_requests/test_iris.sh to see how mucht time a request for iris needs (it sends 200 requests)

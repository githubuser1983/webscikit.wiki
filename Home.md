 websickit is a simple httpserver written in python which can hold multiple machine learning models.
 The models are registered at webscikit.conf, which is a json-file and looks like this:

`{`
  `"/iris": "irismodel.pkl",`
  `"/boston": "bostonmodel.pkl"`
`}`

This means: 
  * load the model saved in the file "irismodel.pkl" at url "/iris" at server startup.
  * load the model saved in the file "bostonmodel.pkl" at url "/boston" at server startup.

When the server starts, it reads the models into main memory and can serve the predictions at the given url.

An example with curl for the iris model is then:
`curl -H "Content-Type: application/json" -X POST -d '{"sepal length (cm)":{"0":5.1,"1":4.9,"2":4.7},"sepal width (cm)":{"0":3.5,"1":3.0,"2":3.2},"petal length (cm)":{"0":1.4,"1":1.4,"2":1.3},"petal width (cm)":{"0":0.2,"1":0.2,"2":0.2},"species":{"0":"setosa","1":"setosa","2":"setosa"}}' http://localhost:8123/iris`

All requests for predictions are sent through POST as a json-file at the given url.


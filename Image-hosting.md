For saving images you can use third party service which based on free amazon hosting.  It was kindly provided by [Yurii Dubinin](https://upsa.epam.com/workload/employeeView.do?employeeId=4060741400009603104#emplTab=general).

Send **POST** request to the host **http://ec2-52-35-85-119.us-west-2.compute.amazonaws.com:8080/picture**.
Body of request should contains  form data field "file"  with binary code of image (see screenshot from postman).

![](http://ec2-52-35-85-119.us-west-2.compute.amazonaws.com:8080/public/a67d963fb77561da6448e2590685ce1f)

Example of response:

`{  "fieldname": "file",
    "originalname": "b85bf28s-960.jpg",
    "encoding": "7bit",
    "mimetype": "image/jpeg",
    "destination": "public/",
    "filename": "fe172288d8be7031eb88f17dbfbf56c6",
    "path": "public/fe172288d8be7031eb88f17dbfbf56c6",
    "size": 99724 }`

You can use field "path" for downloading an image. 
Example: `http://ec2-52-35-85-119.us-west-2.compute.amazonaws.com:8080/public/a67d963fb77561da6448e2590685ce1f`

For make changes or improvment feel free to contact with [Artem Prokhatskyi](https://upsa.epam.com/workload/employeeView.do?employeeId=4060741400007603404#emplTab=general) or with Yurii directly.
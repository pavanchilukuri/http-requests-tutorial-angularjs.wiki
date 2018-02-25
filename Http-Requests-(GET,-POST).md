# Comparing GET and POST methods of HTTP in AngularJS and Angular 5

## Angular JS

GET method

    $http({
      method: "GET",
      url: "http://localhost:3000/record"
    }).then(function mySuccess(response) {
      vm.listHeading = "List of Users"
      vm.serverData = response.data;
    }, function myError(response) {
      console.log(response.statusText);
    });

POST method

    $http({
      method: "POST",
      url: "http://localhost:3000/record",
      headers: {
        'Content-Type': 'application/json'
      },
      data: dataObject
    }).then(function mySuccess(response) {
      vm.serverData = response.data;
    }, function myError(response) {
      console.log(response.statusText);
    });


## Angular 5

Create a service using Angular CLI command 
- **ng generate service service-name** or 
- **ng g s service-name**

### Why create a [Service](https://angular.io/tutorial/toh-pt4) ? 
> Components shouldn't fetch or save data directly and they certainly shouldn't knowingly present fake data. They should focus on presenting data and delegate data access to a service.
Services are a great way to share information among classes that don't know each other. 

In **http.service.ts**:
    
    const httpOptions = {
      headers: new HttpHeaders({
        'Content-Type': 'application/json',
      })
    };
    
    @Injectable()
    export class HttpService {
    
      constructor(private http: HttpClient) { }
    
      url = 'http://localhost:3000/users';
    
      getDataFromServer() {
        return this.http.get(this.url);
      }
    
      postDataToServer(dataObj) {
        return this.http.post(this.url, dataObj, httpOptions);
      }
    
    }

In our Component, inject the above created service in the constructor in order to use our service's methods.  

    export class HttpRequestsComponent implements OnInit {
    
      constructor(private httpSvc: HttpService) { } // Injecting HttpService in the Constructor of our Component
    
      ...
    
      // GET Request
      getData() {
        this.httpSvc.getDataFromServer()
          .subscribe((data) => {
            this.dataFromSever = data;
            console.log(this.dataFromSever);
          })
      }
    
      // POST Request
      submitBtn() {    
        this.httpSvc.postDataToServer(dataObject)
          .subscribe((data) => {
            console.log(data)
          })
      }
    }
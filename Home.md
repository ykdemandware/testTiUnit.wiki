Welcome to the testTiUnit wiki!
## Unit test and code coverage of titanium/appcelerator app with Jasmine, Ti.Unit and Istanbul


### How to get started with unit test and Endless Aisle

1. Clone this repository
2. Go to your terminal and cd to project root location
3. Run ```npm install``` in the terminal
4. Run ```npm test``` to kick off the test.
5. If you would like to add a new test create a file named `<file name>_spec.js` that has the same path under ```spec/app``` following exactly the same structure of the file your are going to test. 
   Eg: if you are testing `app/controllers/associate/login.js` the test file should be `spec/app/controllers/associate/login_spec.js`
6. In your new test file the skeleton of your code should look something like this.
   ```sh
     var proxyquire = require('proxyquire').noCallThru().noPreserveCache();

     describe('path to the file under test', function() {
       var stub = {
         'path of required files in file under test': {
              'some mocked data': {}
          }
        };

       $ = require('tiunit/mockcontroller').createControllerMock('path to the file under test');
       var controllerUnderTest = proxyquire('relative path to the file under test', stub);
       
       describe('a function from controllerUnderTest', function(){
          // test logic
        })

     })
   ```
 7. ##### Libraries
    * **backbone** -  For creating the global backbone namespace and models when there is need for it
    * **undescore** - For creating the global underscore namespace and use it in test if needed
    * **istanbul** - For generating code coverage. with usually resides under `/coverage/lcov-report/index.html` after test finished running
    * **jasmine-console-reporter** - For reporting unit test results in the console
    * **proxyquire** -  For mocking stuff that are not under test in the current file but need to be present. use it    to require the file under test. more info here https://github.com/thlorenz/proxyquire
    * **sinon** - For mocking functions and for spying on objects. more info here http://sinonjs.org
   
    PS: 
       Most of these libraries are instantiated in `global.js` and are available globally in the project.
      Also because we might sometimes need to to test some private apis from the controllers we will some add a conditional export to the end of the controller file that looks like this
      
```sh
    if(Alloy.UNIT_TEST){
        module.exports = {
           init: init,
           deinit: deinit,
           onCountryChange: onCountryChange,
           onLanguageChange: onLanguageChange,
           onCountryApplyClick: onCountryApplyClick,
           onChangeCountryClick: onChangeCountryClick,
           updateLabels: updateLabels,
           showCountrySelector: showCountrySelector,
           showPasswordChangedSuccessfully: showPasswordChangedSuccessfully,
           doLogin: doLogin
       }
   }
```

 8. ##### Testing a promise

   For promises you would usually like to test when the promise is resolved or rejected. 
   For this reason we added the `underscore.deferred` library to the test environment under spec. and just like we mix it with the underscore namespace we do the same in our global.js  file.
   ```sh
    _ = require('underscore');
    _.mixin(require('./underscore.deferred'));
   ```
Sinon has an api called "usingPromise"  which allows you to easily (in a single line) mock a promise resolve or reject and still keep track of the function call.
 
**Eg:**
 
 * mock function for a promise **without** sinon
  ```sh
   function() {
      var deferred = new _.Deferred();
      deferred.resolve();
      return deferred.promise({
           get: modelGet
      });
 }
  ````
 * mock function for a promise **with** sinon
  ```sh
    sinon.stub().usingPromise(new _.Deferred()).resolves({get: modelGet})
  ```


 Now let's mock and test a login server call with promises on Alloy.Model.associate .
    
    
 ###### Controller File under test 
***

```sh
   exports.loginAssociate = function loginAssociate() {
    Alloy.Models.associate.loginAssociate({
            username: 'hello',
            password: 'world'
        })
        .done(function(model) {
            if (model.get('httpStatus') === 200) {
                notify('Logged in Successfully');
            }
        })
        .fail(function(model) {
            if (model.get('httpStatus') !== 200) {
                notify('Failed to login. Invalid username or password');
            }
        })
}
  ``` 

 ###### Controller Test File
***

   ```sh
    describe('changePassword', function() {
    var modelGet = sinon.stub().returns({
        httpStatus: 200
    });

    beforeAll(function() {
        Alloy.Models.associate = {
            loginAssociate: sinon.stub().usingPromise(new _.Deferred()).resolves({get: modelGet})
        }


        controllerUnderTest.loginAssociate();
    });

    it('shoul have called model.get  with the right parameter after promise resolved or promise.done', function() {
        expect(modelGet.calledWith('httpStatus')).toEqual(true)
    })
});

describe('changePassword', function() {
    var modelGet = sinon.stub().returns({
        httpStatus: 401
    });

    beforeAll(function() {
        Alloy.Models.associate = {
            loginAssociate:sinon.stub().usingPromise(new _.Deferred()).rejects({get: modelGet})
        }
        controllerUnderTest.loginAssociate();
    });

    it('shoul have called model.get  with the right parameter after promise rejected or promise.fail', function() {
        expect(modelGet.calledWith('httpStatus')).toEqual(true)
    })
});
   ```

 Of course this is just a simple example. You can change this in a way that works for your test.


 9. ##### Testing a Backbone Model in Endless Aisle and appcelerator
  
To test backbone models/collections we do not need to add any extra exports unless there is a function declared outside of the model/collection definition. Another thing worth mentioning is that the Endless Aisle app does not use the plain Backbone.Model object. We replaced it in the file `lib/alloyAdditions.js` 
like this: 

```sh
  var AssociatedModel = require('backbone-associations').AssociatedModel;
  Backbone.Model = AssociatedModel;
```
So basically we had to do the same replacement in our `global.js` like this

```sh
  var AssociatedModel = require('./backbone-associations').AssociatedModel;
  Backbone.Model = AssociatedModel;
```
One thing to note is that we had to copy the `backbone-associations.js` file over to our spec folder and change it a little bit to fix some `require` path issues. But with this change we are confident that we will be using the same objects as the app when it is running on the device or in the simulator.

Your model unit test file skeleton should look something similar to the code below


```sh

 var proxyquire = require('proxyquire').noCallThru().noPreserveCache();

 describe('app/models/users.js', function() {
   
   // stub for external file we don't care about in this file
    var stub = {
        'logging': sinon.stub()
    };
    
    // Model file
    var modelFileUnderTest = proxyquire('../../../app/models/users.js', stub);
    
    // Reference  to Users Backbone Model class
    var UsersModel = modelFileUnderTest.definition.extendModel(Backbone.Model.extend({
        apiCall: sinon.stub()
    }));
 
    // Reference  to Users Backbone Collection class
    var UsersCollection = modelFileUnderTest.definition.extendCollection(Backbone.Collection.extend({
        apiCall: sinon.stub()
    }));
    
 
    // instance of model to test
    var modelUnderTest = new UsersModel();

    // instance of collection to test
    var collectionUnderTest = new UsersCollection();

     describe('model.functionToTest', function(){
       // test logic
     })

     describe('collection.functiontoTest', function(){
       // test logic
     })
 });

```

 10. ##### Testing a Backbone Model which is associated (one-to-many, many-to-many, etc..) with other models.

With backbone associations testing gets a little bit complicated as we have to mock the associated models.
    
Take a look at the example below:
    

 ###### Model File under test 
***

```sh
var logger = require('logging')('models:baskets', 'app/models/baskets');

/**
 * Model definitions
 */
exports.definition = {
    /**
     * config for the model
     */
    config : {
        model_name : 'baskets',
        secure : true,
        cache : false,
        adapter : {
            type : 'ocapi'
        }
    },

    /**
     * Model extensions
     * @param {Object} Model
     */
    extendModel : function(Model) {
        _.extend(Model.prototype, {

            //----------------------------------------
            // ## VARIABLES

            urlRoot : '/baskets',

            /**
             * Model relations
             */
            relations : [{
                type : Backbone.Many,
                key : 'product_items',
                relatedModel : require('alloy/models/' + ucfirst('productItem')).Model
            }, {
                type : Backbone.One,
                key : 'billing_address',
                relatedModel : require('alloy/models/' + ucfirst('billingAddress')).Model
            }, {
                type : Backbone.Many,
                key : 'shipments',
                relatedModel : require('alloy/models/' + ucfirst('shipment')).Model
            }, {
                type : Backbone.Many,
                key : 'coupon_items',
                relatedModel : require('alloy/models/' + ucfirst('couponItem')).Model
            }, {
                type : Backbone.Many,
                key : 'order_price_adjustments',
                relatedModel : require('alloy/models/' + ucfirst('orderPriceAdjustment')).Model
            }],

            idAttribute : 'basket_id',
            id : 'this',
            checkoutStates : [],

            //----------------------------------------
            // ## FUNCTIONS

            /**
             * syncOnEtagFailure - handling of etag errors that happen on the basket
             * and attempts to fetch the basket again to get a new etag
             * @param {Function} method to call after the fetch basket is done
             * @return {Deferred} promise
             */
            syncOnEtagFailure : function(method) {
                // For the given method, this will check for etag issue and sync the basket to resolve.
                // A request could have been made to the server that resulted in an etag change,
                // but the client never got the response or etag so it is out of date.
                var deferred = new _.Deferred();
                var self = this;
                method().fail(function(failModel, params, options) {
                    var fault = failModel.get('fault');
                    // This is an etag error type
                    if (fault && fault.type && (fault.type === 'PreconditionFailedException' || fault.type === 'InvalidIfMatchException')) {
                        // etag error so sync basket to get new etag
                        logger.info('Calling sync basket to resolve etag error');
                        self.fetchBasket(self.get('basket_id')).done(function() {
                            // sync was a success in resolving etag issue so now make the original request
                            method().done(function(rspModel, params, options) {
                                deferred.resolveWith(rspModel, [rspModel, params, options]);
                            }).fail(function(failModel, params, options) {
                                // Still have a failure, the user will have to try again
                                deferred.rejectWith(failModel, [failModel, params, options]);
                            });
                        }).fail(function(failModel, params, options) {
                            // Sync basket had a problem, the user can try again
                            deferred.rejectWith(failModel, [failModel, params, options]);
                        });
                    } else {
                        // some other failure occurred so reject the request
                        deferred.rejectWith(failModel, [failModel, params, options]);
                    }
                }).done(function(rspModel, params, options) {
                    // sucess on request
                    deferred.resolveWith(rspModel, [rspModel, params, options]);
                });
                return deferred.promise();
            }

        return Model;
    },

    /**
     * extendCollection - extending the backbone collection
     * @param {Object} Collection
     */
    extendCollection : function(Collection) {
        _.extend(Collection.prototype, {
        });

        return Collection;
    }
};


```

As you can see from the code above we have some model associations from other files. We then mock them in the test file to be empty Models (if they were collections  we would mock them to be empty collections ass well) in the stub variable.

```sh
var stub = {
'alloy/models/productItem': {
            Model: Backbone.Model.extend({}),
            Collection: Backbone.Collection.extend({})
}
};
```


After we create a reference to the model class like this 

```sh
var BasketsModel = modelFileUnderTest.definition.extendModel(Backbone.Model.extend({
        apiCall: sinon.stub()
    }));
```
We instantiate the model with an object to ensure that other associated models, especially the ones that are `one-to-many`, to have at least one model in their collection 

```sh
 var mockedBasketsModelData = {
        product_items: [{}],
        billing_address: {},
        shipments: [{}],
        coupon_items: [{}],
        order_price_adjustments: [{}]
    }
 var modelUnderTest = new BasketsModel(mockedBasketsModelData);
```

Below is the full test code for the previous model source code

 ###### Model test file
***
```sh
var proxyquire = require('proxyquire').noCallThru().noPreserveCache();

describe('app/models/baskets.js', function() {

    ucfirst = sinon.stub().callsFake(function(str) {
        return str;
    });

    var stub = {
        
        'logging': sinon.stub().returns({
            info: sinon.stub()
        }),

        'dw/instore/StorefrontHelperSecure': Backbone.Model.extend({
            setModelName: sinon.stub(),
            save: sinon.stub().usingPromise(new _.Deferred()).resolves({
                get: sinon.stub()
            })
        }),

        'alloy/models/productItem': {
            Model: Backbone.Model.extend({})
        },
        'alloy/models/billingAddress': {
            Model: Backbone.Model.extend({})
        },
        'alloy/models/shipment': {
            Model: Backbone.Model.extend({})
        },
        'alloy/models/couponItem': {
            Model: Backbone.Model.extend({})
        },
        'alloy/models/orderPriceAdjustment': {
            Model: Backbone.Model.extend({})
        },
        'alloy/moment': sinon.stub().returns({
            format: sinon.stub().returns('2017-07-01')
        }),
        'EAUtils': {
            toCurrency: sinon.stub().callsFake(function(val) {
                return val;
            })
        }

    };
    var modelFileUnderTest = proxyquire('../../../app/models/baskets.js', stub);
    var BasketsModel = modelFileUnderTest.definition.extendModel(Backbone.Model.extend({
        apiCall: sinon.stub()
    }));
    var mockedBasketsModelData = {
        product_items: [{}],
        billing_address: {},
        shipments: [{}],
        coupon_items: [{}],
        order_price_adjustments: [{}]
    }
    var modelUnderTest = new BasketsModel(mockedBasketsModelData);

    var BasketsCollection = modelFileUnderTest.definition.extendCollection(Backbone.Collection.extend({
        apiCall: sinon.stub()
    }));
    var collectionUnderTest = new BasketsCollection();

    describe('model.syncOnEtagFailure', function() {
        var returnedPromise;
        beforeAll(function() {
            modelUnderTest.apiCall = sinon.stub().usingPromise(new _.Deferred()).resolves();
            Alloy.Models.authorizationToken = {
                fetchToken: sinon.stub().usingPromise(new _.Deferred()).resolves(),
                getToken: sinon.stub().returns('some_token')
            };
            returnedPromise = modelUnderTest.syncOnEtagFailure(sinon.stub().usingPromise(new _.Deferred()).resolves());
        });

        it('should have returned a resolved promise', function() {
            expect(returnedPromise.state()).toEqual('resolved');
        });
    });

    describe('model.syncOnEtagFailure', function() {
        var returnedPromise;
        beforeAll(function() {
            modelUnderTest.apiCall = sinon.stub().usingPromise(new _.Deferred()).resolves();
            Alloy.Models.authorizationToken = {
                fetchToken: sinon.stub().usingPromise(new _.Deferred()).resolves(),
                getToken: sinon.stub().returns('some_token')
            };
            returnedPromise = modelUnderTest.syncOnEtagFailure(sinon.stub().usingPromise(new _.Deferred()).rejects({
                get: sinon.stub().returns({
                    type: 'PreconditionFailedException'
                })
            }, {}, {}));
        });

        it('should have returned a rejected promise', function() {
            expect(returnedPromise.state()).toEqual('rejected');
        });
    });
});
```

### Installation (if you are starting a fresh project from scratch)


1.	Clone this repository
2.	Go to your terminal and cd to project root location
3.	Run ```npm install``` in the terminal
4.	Create a directory named “spec” under the root location of your project
5.	Navigate to node_modules/tiunit/ , copy helpers directory and paste it under “spec”
6.	Navigate to node_modules/tiunit/support, copy parser.json it under “spec/support”
7.	Copy jasmine.son from this repo  and paste it under “spec/support”
8.	Copy config.json and global.js from this repo  and paste them under “spec”
9.	Supply the right path to the rootDir property in config.json if you will be needing the root directory path later on in your code
10.	Supply the right path to the path property in parser.json
11.	All your testfiles should end with ```spec.js``` and they should all go under the “spec” directory


### Writing your test

Let assume that we want to test the controller under /app/controllers/index.js which contains the code bellow

```sh
function doClick(e) {
    Ti.UI.createAlertDialog({
        message: $.label.text,
        ok: 'Okay',
        title: 'File Deleted'
    }).show();
}

$.index.open();

function isNetworkPresent() {
    if (_.isEqual(Ti.Network.NETWORK_NONE, Ti.Network.getNetworkType())) {
        Ti.API.warn('Please connect to a network and try again');
        console.log('The network is not present');
        return false;
    } else {
        Ti.App.fireEvent('bar');
        console.log('The network is present');
        return true;
    }
}

module.exports = {
    isNetworkPresent: isNetworkPresent,
    doClick: doClick
};

```

Now let's create helloworld_spec.js under the spec folder

```sh

describe('test begin...', function() {
    /*
     * Creates all gloal functions
     */
    require('./global.js');

    var config = require('./config.json');

    /*
     * Get the Ti namespace from the enclosed api.jsca
     */
    Ti = require('tiunit/jsca.api.parser').parse();

    /*
     * Get the Ti namespace from your own api.jsca
     */
    // Ti = require('tiunit/jsca.api.parser').parseFromConfig();

    /*
     * Typically, your controller contains a lot of references to objects and properties in it's view, which are referenced on $:
     */
    // Generate the mock for $
    $ = require('tiunit/mockcontroller').createControllerMock(config.rootDir + '/app/controllers/index.js');

    // mocking $.label.text
    $.label = {
        text: 'hello world'
    };

    // Controller we are going to test
    var controllerUnderTest = require('../app/controllers/index.js');


    beforeEach(function() {
        console.log(L('=============================== Initializing spec  ==============================='));
        spyOn(Ti.API, 'warn');
        spyOn(Ti.App, 'fireEvent');
    });

    it('returns true when there is no network available', function(done) {
        spyOn(Ti.Network, 'getNetworkType').and.returnValue(Ti.Network.NETWORK_NONE);

        var result = controllerUnderTest.isNetworkPresent();

        expect(result).toBe(false);
        expect(Ti.API.warn).toHaveBeenCalledWith("Please connect to a network and try again");
        done();
    });

    it('returns true when there is network available', function(done) {
        spyOn(Ti.Network, 'getNetworkType').and.returnValue(Ti.Network.NETWORK_WIFI);

        var result = controllerUnderTest.isNetworkPresent();

        expect(result).toBe(true);
        expect(Ti.App.fireEvent).toHaveBeenCalledWith("bar");
        expect(Ti.API.warn).not.toHaveBeenCalled();
        done();
    });

    it('On click', function(done) {

        spyOn(Ti.UI, 'createAlertDialog').and.returnValue({
            //mocking the show function
            show: function() {}
        });
        controllerUnderTest.doClick();

        expect(Ti.UI.createAlertDialog).toHaveBeenCalled();
        done();
    });

});


```
#### Mocking the Ti namespace

The framework generates a mock for the whole Ti namespace, based on api.jsca. The mock can be generated on the embedded api.jsca but also on your own version of api.jsca.

Get the Ti namespace from the enclosed api.jsca

```sh
Ti = require('tiunit/jsca.api.parser').parse();
```
Get the Ti namespace from your own api.jsca 

```sh
//Have not really figured out the real difference between parse() and parseFromConfig()
Ti = require('tiunit/jsca.api.parser').parseFromConfig();
```

If you want to use your own api.jsca, the path (folders only) to your local api.jsca configuration must be configured in support/parser.json:

```sh
{
  "path": "/Applications/Appcelerator\\ Studio/plugins/com.appcelerator.titanium.core_3.1.2.<find this number by navigation to the plugins dir under /Applications/Appcelerator\\ Studio/plugins >/resources/jsca"
}
```
(it's best to exclude parser.json in your .gitignore file)

As you can see from the test source code above there is a lot of mocking involved in writing the unit test with Ti.Unit. Testing most of your functionalities also will required you to export or expose a lot of functions that you would not normally expose. This seems to be the only way, unless the private functions were themselves called by another public one.

### package.json
location: project/package.json
```sh
{
    "devDependencies": {
        "jasmine": "^2.5.3",
        "tiunit": "git+ssh://git@github.com/aca-mobile/ti-unit.git#1.1.1"
    },
    "dependencies": {
        "istanbul": "^0.4.5"
    },
    "scripts": {
        "test": "istanbul cover --include-all-sources   -x **/Resources/** -x **/build/** -x **/spec/** -x **/plugins/** jasmine"
    }
}
```
This file allows the node package manager to download all the module dependencies when you run ```npm install```

There are **three** modules required here:

* **jasmine**

  Source - https://github.com/jasmine/jasmine-npm

  Docs - https://jasmine.github.io/2.5/introduction

* **tiunit**

  Source - https://github.com/aca-mobile/ti-unit

  Docs - https://github.com/aca-mobile/ti-unit/wiki

* **istanbul**

  Source - https://github.com/gotwarlost/istanbul

  Docs - https://github.com/gotwarlost/istanbul


### config.json

location: project/spec/config.json
```sh
{
    "rootDir": "/Users/ykwasi/Documents/Appcelerator_Studio_Workspace/testTiUnit"
}
```
I created the config.json file to host all your configurations. Right now it only contains the rootDir (project root directory) which is suppose to be set with the full path to your project. Requiring this file in your test allows you to have access to rootDir. More properties could be added at will.

Eg:
```sh
var config = require('./config.json');
$ = require('tiunit/mockcontroller').createControllerMock(config.rootDir + '/app/controllers/index.js');
```
### global.js

location: project/spec/global.js

The global.js file can contain all the global function like L bellow:

```sh
L = function(s) {
    return s;
};
```


### Execute your tests

To execute your tests go to your terminal and ```cd``` to project root location an run ``` npm test``` in the terminal.
Running npm test will basically call on Istanbul to run code coverage and jasmine to run all the files with spec.js using the following command specified in the package.json file.

```sh
istanbul cover --include-all-sources   -x **/Resources/** -x **/build/** -x **/spec/** -x **/plugins/** jasmine
```
The ```-x [dir or file]``` in the command just tell Istanbul which directory to ignore when running code coverage. This can be modified at will.

### Istanbul Code coverage

After your test has finished running, Istanbul generate a code coverage report under the root directory called "coverage". 
To see the report open the file "coverage/lcov-report/index.html" in your web browser.
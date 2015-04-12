### In-App Products
The Skubit IAB library allows you to sell (in bitcoin) digital content from within your application. These items could be anything from e-books to in-game virtual currency. Similar to Google Play in-app, you are responsible for delivery of the digital content to the user. 

#### Product Types
Skubit IAB supports managed in-app purchases with experimental support for subscriptions. 


### Console
Skubit has a web console for managing of products. You can provide a title, description and price for the item. You can set prices in BTC, USD or EUR. The USD and EUR prices are converted to BTC prices 4 times a day. There is also an option for importing Google Play in-app csv files into Skubit, saving you a lot of time porting over your application products.

https://catalog.skubit.com

### Sample Application
The best application to look at on getting started is the Skubit Comic Reader. This application uses the IAB library for purchasing of comics.

https://github.com/skubit/skubit-comics

### Aidl Service file
https://github.com/skubit/skubit-iab/blob/master/app/src/main/aidl/com/skubit/android/billing/IBillingService.aidl
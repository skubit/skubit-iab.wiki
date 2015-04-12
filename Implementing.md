### Checking if IAB is installed
The first action you application must take is to see if Skubit IAB is currently installed on the system.

    public static boolean isIabInstalled(PackageManager pm) {
        try {
            pm.getPackageInfo("com.skubit.iab", PackageManager.GET_META_DATA);
        } catch (PackageManager.NameNotFoundException e) {
            return false;
        }
        return true;
    }

You will need another method to get the correct intent:

    public static Intent getIabIntent() {
        try {
            return new Intent(Intent.ACTION_VIEW,
                    Uri.parse("market://details?id=com.skubit.iab"));
        } catch (android.content.ActivityNotFoundException anfe) {
            return new Intent(Intent.ACTION_VIEW,
                    Uri.parse("https://play.google.com/store/apps/details?id=com.skubut.iab"));
        }
    }

So before taking any action which requires IAB, call something similar to:

    if(!isIabInstalled(getPackageManager())) {
        startActivityForResult(getIabIntent(), Utils.PLAY_CODE);
    }

When the user returns to your app from Google Play, you can then call the startBillingService method

    protected void onActivityResult(int requestCode, int resultCode, Intent data) {
        super.onActivityResult(requestCode, resultCode, data);
         if(requestCode == Utils.PLAY_CODE) {
            startBillingService();
        }
    }

### Starting the Billing Service
Create the startBillingService method that we used in part 1.

    private void startBillingService() {
        bindService(getBillingServiceIntent(), mServiceConn, Context.BIND_AUTO_CREATE);
    }


    public static Intent getBillingServiceIntent() {
        Intent service = new Intent("com.skubit.iab.billing.IBillingService.BIND");
        service.setPackage(serviceName);
        return service;

    }

Within your onCreate method, you will need to set the BillingService and start it.

        mServiceConn = new ServiceConnection() {

            @Override
            public void onServiceConnected(ComponentName className, IBinder service) {
                mService = IBillingService.Stub.asInterface(service);
            }

            @Override
            public void onServiceDisconnected(ComponentName arg0) {
                mService = null;
            }
        };

        startBillingService();


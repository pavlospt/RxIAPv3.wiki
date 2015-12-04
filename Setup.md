For the initialisation of the Library all you need to do, is add the following line in your Application's ```onCreate()```

```
BillingProcessor.init(this);
```

This line lets the ``BillingProcessor`` initialise its internal caching storage.

After having done this you can create a new ``BillingProcessor`` on your ``Activity`` and provide it with a Context, your License Key from your Developer Console and a Merchant ID (for extended checks on the validity of the purchases) (optionally).

In the same Activity you also need to implement the ``BillingProcessorListener`` interface which handles the events produced from the non-Rx method calls of the ``BillingProcessor``.

The last step is to add the following line in your Activity's ``onActivityResult``
```
if(!billingProcessor.handleActivityResult(requestCode, resultCode, data)){
    super.onActivityResult(requestCode, resultCode, data);
}
```
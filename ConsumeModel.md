#Properties of the Model

```
private final TransactionDetails transactionDetails;
private final PurchaseDataModel purchaseDataModel;
private final String productId;
private final Throwable throwable;
private int errorCode = Constants.ERROR_CODE_DEFAULT_VALUE;
private String errorMessage;
```

#Convenience Methods provided except for getters

```
boolean isSuccess();
```
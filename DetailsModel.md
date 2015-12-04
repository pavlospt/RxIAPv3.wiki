#Properties of the Model

```
private int errorCode = Constants.ERROR_CODE_DEFAULT_VALUE;
private String errorMessage;
private SkuDetails skuDetail;
private List<SkuDetails> skuDetailsList;
```

#Convenience Methods provided except for getters

```
boolean isSuccess();
boolean hasError();
boolean hasMany();
boolean hasOne();
```
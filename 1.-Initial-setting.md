Primary configuration example (with `NConfig` instance):

```java
public class App extends Application {

    @Override
    public void onCreate() {
        super.onCreate();
        NConfig netConfig = NConfig.getInstance();
        netConfig.setWriteLogs(true); // Default
        netConfig.setDefaultNBuilderListener(new NConfig.NBuilderDefaultListener() {
            @Override
            public NBuilder defaultConfig(NBuilder nBuilder) {
                return nBuilder
                        .setHost("https://example.com/api")
                        .addHeader("Accept-Language", Locale.getDefault().toString());
            }
        });
        netConfig.addOnErrorDefaultListener(new NConfig.OnErrorDefaultListenerWithCode(404) {
            @Override
            public void onError(NResponseModel responseModel) {
                // Intercepted error 404
            }
        });
    }
}
```
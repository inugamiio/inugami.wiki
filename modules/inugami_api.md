
```xml
<dependency>
  <groupId>io.inugami</groupId>
  <artifactId>inugami_api</artifactId>
  <version>2.1.0</version>
</dependency>
```

Inugami_api module contains all basic java objects using by Inugami project. 
It's contains also some fundamental tools and models.

This module have less dependencies as possible. We can found as dependencies :

- org.slf4j:slf4j-api
- org.projectlombok:lombok
- com.fasterxml.jackson.core:jackson-annotations
- com.thoughtworks.xstream:xstream (xstream annotation isn't in seperated artifact, so we need to import all xstream dependency in this module)

## Functionals interfaces


### Functionals


#### Builder

This functional interface allows for the design of basic builder.

```java
package io.inugami.api.models;
@FunctionalInterface
public interface Builder<T> {
    T build();
}
```

#### ConsumerWithException

When a consumer uses data, exception can occur. To manage this use case, the **ConsumerWithException<T>**
has been designed.

```java
package io.inugami.api.functionnals;
@FunctionalInterface
public interface ConsumerWithException<T> {
    void process(T value) throws Exception;
}
```


#### ErrorCodeResolver

**ErrorCodeResolver** is used to resolve an error code from exception. This interface is designed to 
be used as strategy pattern,

```java
package io.inugami.api.exceptions;
@FunctionalInterface
public interface ErrorCodeResolver {
    ErrorCode resolve(Throwable exception);
}
```

#### FilterFunction

The **FilterFunction** is design to have a semantic term to designate a filter.

```java
package io.inugami.api.functionnals;
@FunctionalInterface
public interface FilterFunction<T> {
    boolean accept(T input);
}
```


#### FunctionWithException

When a generic function is used, it can throw an exception. To materialize this principle, the **FunctionWithException** is designed. You can specify the input, output and exception types.

```java
package io.inugami.api.functionnals;
@FunctionalInterface
public interface FunctionWithException<I, O, E extends Throwable> {
    O process(I input) throws E;
}
```


#### JsonUnmarshalling

The unmarshalling process is a very commons process in software application.
But in many case, your implementation only need to invoke this process. The 
concrete implementation doesn't matter. The **JsonUnmarshalling** interface is 
designed to provide an unmarshalling solution without the requirement to specify 
how the application should do it.

```java
package io.inugami.api.mapping;
@FunctionalInterface
public interface JsonUnmarshalling {
    <T> T process(String value);
}
```

#### Mapper

Most commonly used to materialize the mapper pattern. 

```java
package io.inugami.api.mapping;

@FunctionalInterface
public interface Mapper<OUT, IN> {
    OUT mapping(IN data);
}
```

#### PostProcessing

The **PostProcessing<T>** interface is designed to materialize a visitor pattern.
In Inugami, it is used to manipulate data after it has been recovered.

```java
package io.inugami.api.mapping;
@FunctionalInterface
public interface PostProcessing<T> {
    void postProcessing(T context) throws TechnicalException;
}
```



#### TaskFinishListener

Inugami heavily use multi-threading principle. To handle when a task is completed, you can create listeners. To designed this listener we have the **TaskFinishListener** interface. This interface can be used in common use cases.

```java
package io.inugami.api.listeners;
@FunctionalInterface
public interface TaskFinishListener {
    void onFinish(long time,
                  long delais,
                  String name,
                  Object result,
                  Exception error);
}
```


#### TaskStartListener
Inugami heavily use multi-threading principle. To handle when a task starting, you can create listeners. To designed this listener we have the **TaskStartListener** interface. This interface can be used in common use cases.

```java
package io.inugami.api.listeners;
@FunctionalInterface
public interface TaskStartListener {
    void onStart(long time, String name);
}
```

#### TriConsumer

In Java we have the Consumer and BiConsumer interfaces. But in specific use case, we need  to have three parameters. The **TriConsumer** is designed for that. However, if you have more than three parameters, the best approach is to define a
 DTO object as parameter.

```java
package io.inugami.api.functionnals;
@FunctionalInterface
public interface TriConsumer<F, S, T> {
    void accept(F firstValue, S secondValue, T thirdValue);
}
```

#### ValidatorFunction

Basically, the **ValidatorFunction** is designed to create a validation strategy.
Your implementation should have a list of **ValidatorFunction** and execute all of them. If one of them throw an exception, you know that your input is not valid.

```java
package io.inugami.api.functionnals;
@FunctionalInterface
public interface ValidatorFunction<T, E extends Exception> {
    void validate(T input) throws E;
}
```

#### VoidFunction

The Java **Function** interface should return a value. However if you need only to invoke a handler without a result you need a functional interface such as **VoidFunction**.

```java
package io.inugami.api.functionnals;
@FunctionalInterface
public interface VoidFunction {
    void process();
}
```

#### VoidFunctionWithException

The Java **Function** interface should return a value. However if you need only to invoke a handler without a result you need a functional interface such as **VoidFunctionWithException**. The **VoidFunctionWithException** inteface is designed 
to manage the potential exception that a function can throw.

```java
package io.inugami.api.functionnals;
@FunctionalInterface
public interface VoidFunctionWithException {
    void process() throws Exception;
}
```

#### StringDataCleaner

Commonly used in Inugami to obfuscate data. 

```java
package io.inugami.api.tools;
@FunctionalInterface
public interface StringDataCleaner {
    
    default boolean accept(String data) {
        return true;
    }
    
    String clean(String data);
    
    default String replaceAll(Pattern regex, String data, String replacement) {
        return StringTools.replaceAll(regex, data, replacement);
    }
}
```



### Utility intefaces

#### ApplyIfNotNull

Most facet than interface, The **ApplyIfNotNull** interface allow to prevent NullPopinterException.

```java
package io.inugami.api.functionnals;
import java.util.function.Consumer;

public interface ApplyIfNotNull {
    default <T> void applyIfNotNull(T data, Consumer<T> consumer) {
        if (data != null) {
            consumer.accept(data);
        }
    }
    
    default <T> void applyIfNotNull(T data,
                                    T defaultValue,
                                    Consumer<T> consumer) {
        consumer.accept(data ## null ? defaultValue : data);
    }
}
```


#### ApplyIfNotNullAndSameType

Same as **ApplyIfNotNull** but it will check also the data type.

```java
package io.inugami.api.functionnals;
public interface ApplyIfNotNullAndSameType {
    default <T, R> void ifNotNullAndSameType(T data, 
                                             Function<? super T, ? extends R> mapper,
                                             Consumer<R> consumer) {
        // ...
    }
    
    default Function<Object, String> buildStringMapper() {
        return v -> v instanceof String ? (String) v : null;
    }
}
```

#### ApplyIfNull

Same as **ApplyIfNotNull** but it will invoke the supplier only if the data is null.

```java
package io.inugami.api.functionnals;
public interface ApplyIfNull {
    default <T> T applyIfNull(T data, Supplier<T> supplier) {
        // ...
    }
}
```


#### FunctionMustThrow

Commonly used in unit test, the **FunctionMustThrow** interface design a function who will throw an exception. This approach is very helpful to verify error code returned.

```java
package io.inugami.api.functionnals;

public interface FunctionMustThrow {
    default void mustThrow(VoidFunctionWithException function) throws TechnicalException {
        // ..
    }
}
```

### Generic interface
The **ExceptionWithErrorCode** is designed to be a type maker. With this interface we are able to
identify an exception with an error code.

```java
package io.inugami.api.exceptions;

public interface ExceptionWithErrorCode {
    ErrorCode getErrorCode();
}
```

#### JsonObject

In Inugami all information should be able to be converted to the JSON format. 
The **JsonObject** interface can track all serializable objects and offers
a generic solution for marshalling the current object.

```java
package io.inugami.api.models.data.basic;
public interface JsonObject extends JsonObjectToJson, ClonableObject<JsonObject> {
    
    default <T extends JsonObject> T convertToObject(byte[] data, Charset encoding) {
        // ...
    }
    
    @Override
    default JsonObject cloneObj() {
       // ...
    }
    
}
```

#### NamedComponent

Used for SPI implementations or Inugami plugin, the **NamedComponent** allows to retrieve the
component name.

```java
package io.inugami.api.tools;
public interface NamedComponent {
    default String getName() {
        return this.getClass().getSimpleName();
    }
}
```

#### Strategy<IN, OUT>

The **Strategy<IN, OUT>** interface is designed to materialize the strategy pattern.

```java
package io.inugami.api.models.tools;
public interface Strategy<IN, OUT> {
    boolean accept(IN inputData);
    
    OUT process(IN inputData) throws StrategyException;
}
```


To be able to create a list of strategies,  in Inugami we have the **DefaultStrategy** implementation. 
For use easily, The **DefaultStrategy** use lombok builder 

```java
package io.inugami.api.models.tools;
@AllArgsConstructor
@Builder
public class DefaultStrategy<IN, OUT> implements Strategy<IN, OUT> {

    private final Function<IN, Boolean> accept;
    private final Function<IN, OUT>     process;

    @Override
    public boolean accept(final IN inputData) {
        return accept == null ? true : accept.apply(inputData);
    }

    @Override
    public OUT process(final IN inputData) throws StrategyException {
        return process == null ? null : process.apply(inputData);
    }
}
```



#### DAO

The **DAO** allows to define the design pattern **Data access object**. 
This interface can execute all **CRUD** method on a model how implement the **Identifiable<PK>** interface.

```java
package io.inugami.api.dao;
public interface Dao extends Serializable {
    //@formatter:off
    
    /**
     * Allow to get a entity from uid .
     *
     * @param <E> Entity type
     * @param <PK> Entity UID type
     * @param type entity type class
     * @param uid entity uid
     * @return the entity
     * @throws DaoEntityNotFoundException if entity isn't found in datasource
     * @throws DaoException if exception is occur.
     */
     <E extends Identifiable<PK>, PK extends Serializable> 
     E getByUid(final Class<? extends E> type,final PK uid) throws DaoEntityNotFoundException, DaoException;
    
     /**
      * Allow to get entities by uid
      * @param type Entities type
      * @param uids  entities uids
      * @return empty or list of entities
      * @throws DaoEntityNotFoundException
      * @throws DaoException
      */
     <E extends Identifiable<PK>, PK extends Serializable> 
     List<E> getByUids(final Class<? extends E> type,final List<PK> uids) throws DaoEntityNotFoundException, DaoException;
     
    /**
     * Allow to get a entity.
     *
     * @param <E> Entity type
     * @param entity reference
     * @return the entity
     * @throws DaoEntityNotFoundException if entity isn't found in datasource
     * @throws DaoException if exception is occur.
     */
    <E extends Identifiable<PK>, PK extends Serializable> 
    E get(final E entity) throws DaoEntityNotFoundException,DaoException;
    
    // =====================================================================
    // REFRESH
    // =====================================================================
    /**
     * Refresh.
     * 
     * @param <E> the element type
     * @param entity the entity
     * @throws DaoException the dao exception
     */
    <E extends Identifiable<PK>, PK extends Serializable>
    void refresh(final E entity) throws DaoEntityNotFoundException,DaoException;
    
    // =====================================================================
    // SAVE
    // =====================================================================
    /**
     * Save.
     * 
     * @param <E> the element type
     * @param entity the entity
     * @throws DaoException the dao exception
     */
    <E extends Identifiable<PK>, PK extends Serializable>
    void save(final E entity, final Class<? extends E> type) throws DaoException;
    
    /**
     * Save.
     * 
     * @param <E> the element type
     * @param listEntity the list entity
     * @throws DaoException the dao exception
     */
    <E extends Identifiable<PK>, PK extends Serializable>
    void save(final List<E> listEntity,final Class<? extends E> type) throws DaoException;
    
    // =====================================================================
    // MERGE
    // =====================================================================
    
    /**
     * Merge.
     * 
     * @param <E> the element type
     * @param entity the entity
     * @return the e
     * @throws DaoException the dao exception
     */
    <E extends Identifiable<PK>, PK extends Serializable> 
    E merge(final E entity, final Class<? extends E> type) throws DaoException;
    
    /**
     * Merge.
     * 
     * @param <E> the element type
     * @param listEntity the list entity
     * @throws DaoException the dao exception
     */
    <E extends Identifiable<PK>, PK extends Serializable>
    void merge(final List<E> listEntity, final Class<? extends E> type) throws DaoException;
    
    
    // =====================================================================
    // REGISTER
    // =====================================================================
    /**
     * Allow to register and save non existing entities or merge existing. 
     * @param entities  all entities to register
     * @param type entity class type
     * @throws DaoException if excpetion is occur
     */
    <E extends Identifiable<PK>, PK extends Serializable>
    SaveEntitiesResult<E> register(final List<E> entities, final Class<? extends E> type) throws DaoException;
    
    
    // =====================================================================
    // FIND
    // =====================================================================
    
    /**
     * Find all.
     * 
     * @param <E> the element type
     * @param type the type
     * @return the list
     * @throws DaoException the dao exception
     */
    <E extends Identifiable<PK>, PK extends Serializable> List<E> 
    findAll(Class<? extends E> type) throws DaoException;
    
    /**
     * Find.
     * 
     * @param <E> the element type
     * @param type the type
     * @param first the first
     * @param pageSize the page size
     * @param field the field
     * @param sortOrder the sort order
     * @param filters the filters
     * @return the list
     * @throws DaoException the dao exception
     */
    <E extends Identifiable<PK>, PK extends Serializable>
    List<E> find(Class<? extends E> type, final int first, final int pageSize, final String field,final String sortOrder,Map<String, String> filters) throws DaoException;
    
    // =====================================================================
    // COUNT
    // =====================================================================
    /**
     * Count.
     * 
     * @param type the type
     * @return the int
     * @throws DaoException the dao exception
     */
    <E extends Identifiable<PK>, PK extends Serializable> 
    int count(final Class<? extends E> type) throws DaoException;
    
    /**
     * Count.
     * 
     * @param filters the filters
     * @param type the type
     * @return the int
     * @throws DaoException the dao exception
     */
    <E extends Identifiable<PK>, PK extends Serializable>
    int count(final Map<String, String> filters, final Class<? extends E> type) throws DaoException;
    
    // =====================================================================
    // DELETE
    // =====================================================================
    /**
     * Delete.
     * 
     * @param <E> the element type
     * @param <PK> the generic type
     * @param entity the entity
     * @throws DaoException the dao exception
     */
    <E extends Identifiable<PK>, PK extends Serializable>
    void delete(E entity, final Class<? extends E> type) throws DaoEntityNotFoundException, DaoException;
    
    /**
     * Delete.
     * 
     * @param <E> the element type
     * @param <PK> the generic type
     * @param uid the uid
     * @param type the type
     * @throws DaoException the dao exception
     */
    <E extends Identifiable<PK>, PK extends Serializable>
    void delete(final PK uid,final Class<? extends E> type) throws DaoEntityNotFoundException,DaoException;
    
    /**
     * Allow to delete entities
     * 
     * @param entity
     * @param type
     * @throws DaoEntityNotFoundException
     * @throws DaoException
     */
    <E extends Identifiable<PK>, PK extends Serializable>
    void delete(final List<E> entity, final Class<? extends E> type) throws DaoEntityNotFoundException,DaoException;
    
    /**
     * Allow to delete entities by uids
     * 
     * @param uids
     * @param type
     * @throws DaoEntityNotFoundException
     * @throws DaoException
     */
    <E extends Identifiable<PK>, PK extends Serializable>
    void deleteByIds(final List<PK> uids, final Class<? extends E> type) throws DaoEntityNotFoundException,DaoException;
    
    //@formatter:on
}
```




### Concurrency intefaces
#### FutureData<T>

Inugami heavily use multi-threading principle. All tasks will return a **FutureData<T>**.

```java
package io.inugami.api.providers.concurrent;
public interface FutureData<T> {
    String getChannel();
    Future<T> getFuture();
    T getData();
    GenericEvent getEvent();
    long getTimeout();
    TimeUnit getTimeUnit();
    List<OnDoneFunction<T>> onDone();
    List<OnErrorFunction<T>> onError();   
    ProviderTask getTask();
}
```

#### LifecycleBootstrap

Some components required to have an initialization and shutdown process. 
To desgin this approach in Inugami we have the **LifecycleBootstrap**.
Commonly used on Inugai main thread manager and SSE context.

```java
package io.inugami.api.providers.concurrent;
public interface LifecycleBootstrap {
    void start();
    void shutdown();
}
```


#### OnDoneFunction<T>

Inugami use events to retrieve information. To be able to aggregate information Inugami required to known 
when a provider have complete its process. The **OnDoneFunction<T>** is designed to intercept this event.

```java
package io.inugami.api.providers.concurrent;
@FunctionalInterface
public interface OnDoneFunction<T> {
    T onDone(T resultData,
             GenericEvent currentEvent,
             String channel);
}
```

#### OnErrorFunction<T>

Inugami use events to retrieve information. To be able to aggregate information Inugami required to known 
when a provider have complete its process. 
The **OnErrorFunction<T>** is designed to intercept the case where a provider throws an error.

```java
package io.inugami.api.providers.concurrent;
public interface OnErrorFunction<T> {
    T onError(GenericEvent event,
              String channel,
              Callable<ProviderFutureResult> task,
              Exception error);
}
```
#### OnStart

The **OnStart** is very generic functional interface to invoke listeners when some tasks starting.

```java
package io.inugami.api.providers.concurrent;
@FunctionalInterface
public interface OnStart {
    void process();
}
```

### Inugami event processing
#### Aggregator

In Inugami, a lot of events are managed. Each event retrieves information from a provider.
Inugami has two event types:

* simple event : which only one query for a provider
* composite :  which multi queries on multi providers. However, to ensure coherent data, an **Aggregator** is required to aggreate results form each provider.

```java
package io.inugami.api.providers;
public interface Aggregator {
    ProviderFutureResult aggregate(List<ProviderFutureResult> data) throws ProviderException;
}
```

#### ClassBehaviorParametersSPI

Inugami use a lot of SPI implementation, Some components required to be configured. 
SPI implementation required to have on implementation a constructor without parameters.
In Java is not possible to create an final SPI implementation with some initialized fields.
To do it, the **ClassBehaviorParametersSPI** allows to build a newer SPI instance with given
configuration.


```java
package io.inugami.api.processors;

public interface ClassBehaviorParametersSPI {
    boolean accept(Class<?> clazz);
    <T> T build(ClassBehavior behavior, ConfigHandler<String, String> config);
}
```

#### ConfigHandler

In Inugami, the **ConfigHandler** is the root principle for configuration management.
All configuration in Inugami are sent to components with this object.
The configuration in Inugami are not static, values or functions can be injected or invoked 
using specific tags. To inject properties, use mustache template (`{{someValue}}`).
For functions, it's the same approach than **EL**  expression (`#{myFunction(param1, param2)}`)


```java
package io.inugami.api.processors;

public interface ConfigHandler<K, V> extends Map<K, V> {
    V applyProperties(V value);
    String grabOrDefault(K key, String defaultValue);
    String grab(K key);
    String grab(String message, K key);
    Integer grab(K key, int defaultValue);
    Integer grabInt(K key);
    Integer grabInt(K key, Integer defaultValue);
    long grabLong(String key, long defaultValue);
    boolean grabBoolean(K key);
    boolean grabBoolean(K key, boolean defaultValue);
    Double grab(K key, double defaultValue);
    Double grabDouble(K key);
    <T> T grabJson(K key, String json, JsonUnmarshalling unmarshaller);
    <T> T grabJson(K key, JsonUnmarshalling unmarshaller);
    <T> T grabJson(K key, Object jsonObj, JsonUnmarshalling unmarshaller);
    ConfigHandler<K, V> optionnal();
    List<String> grabValues(String prefix);    
}
```

#### NoForcingEventProvider

In Inugami, it's possible to force providers invocation. However, some providers mustn't be forced.
In this case we have the **NoForcingEventProvider** to prevent this action.

```java
package io.inugami.api.providers;

public interface NoForcingEventProvider {   
}
```

#### Processor

In Inugami, when a provider retrieve the data, it can invoke a Processor to manipulate and transform the data. For example, if we have a SQL provider how retrieve information from a table, the data should not be formatted directly as time serie data. In this case the Processor will transform your entity to another format.

```java
package io.inugami.api.processors;
public interface Processor extends NamedComponent {
    ProviderFutureResult process(GenericEvent event, ProviderFutureResult data) throws ProcessorException;
}
```

#### PropertiesProducerSpi

In Inugami, the root configuration is defined in XML files. One XML file per plugin with another XML to define all events. It's possible to define properties in the plugin XML file. However, if your plugin 
required to generate programmatically some properties, use the **PropertiesProducerSpi**. It's a SPI 
interface, so it's required to create the file **/META-INF/services/io.inugami.api.spi.PropertiesProducerSpi** with all implementations. 

```java
package io.inugami.api.spi;

public interface PropertiesProducerSpi {
    Map<String, String> produce();
    
    default Map<String, String> producerFromClasses(Class<?>... classes) {
        // ...
    }
}
```

#### Provider

Inugami is a solution that gathers information from various sources, combines it and sends it to the front-end. 
To accomplish this, Inugami uses data providers, which are represented by the **Provider** interface. 
These providers have two main functions :
* first one is **callEvent**, which which retrieves data and takes in an event (simple or composite) and plugin information
* the second is the **aggregate**, which is used to process the data once it has been retrieved and is only activated when "callEvent" is run with a composite event.

```java
package io.inugami.api.providers;

public interface Provider extends NamedComponent {
   
    <T extends SimpleEvent> FutureData<ProviderFutureResult> callEvent(T event, Gav pluginGav);
    
    ProviderFutureResult aggregate(List<ProviderFutureResult> data) throws ProviderException;
    
    String getType();
    
    default long getTimeout() {
        return 0l;
    }
    
    default ConfigHandler<String, String> getConfig() {
        return null;
    }
}
```

#### ProviderCallbackOnError

The **ProviderCallbackOnError** allows to intercept provider error.

```java
package io.inugami.api.providers;
@FunctionalInterface
public interface ProviderCallbackOnError {
    void process(Exception error);
}
```

#### ProviderCallbackOnSuccess

The **ProviderCallbackOnError** allows to intercept provider successfully processing.

```java
package io.inugami.api.providers;

@FunctionalInterface
public interface ProviderCallbackOnSuccess {
    void sendData(String data);
}
```

#### ProviderForce

The **ProviderForce** is an interface marker to identify all providers how allow to force retrieve information.

```java
package io.inugami.api.providers;
public interface ProviderForce {
    <T extends SimpleEvent> ProviderFutureResult callEvent(T event);
}
```

#### ProviderRunner

The **ProviderRunner** allow to abstract the concrete implementation of provider runner.
The main implementation is **io.inugami.core.providers.MultiThreadedProviderRunner**

```java
package io.inugami.api.providers;

public interface ProviderRunner {
    Future<ProviderFutureResult> run(String name, ProviderTask tasks);
}
```

#### ProviderTask

In Inugami, providers should be run in parallel threads. To run provider tasks in thread pool we need a **Callable** type.
The **ProviderTask** represent a **Callable** that will return a **ProviderFutureResult** object.

```java
package io.inugami.api.providers.task;

public interface ProviderTask extends Callable<ProviderFutureResult> {
    
    @Override
    default ProviderFutureResult call() throws Exception {
        return callProvider();
    }
    GenericEvent getEvent();
    Gav getPluginGav();
    ProviderFutureResult callProvider();
}
```

#### ProviderWithHttpConnector

The **ProviderWithHttpConnector** is design to configure HTTP connector on **Provider**.

```java
package io.inugami.api.providers;

public interface ProviderWithHttpConnector {

    default int getTimeout(ConfigHandler<String, String> config, int defaultValue) {
       // ...
    }
    
    default int getTimeout(ConfigHandler<String, String> config, String name, int defaultValue) {
     // ...
    }
    
    default int getMaxConnections(ConfigHandler<String, String> config, int defaultValue) {
     // ...
    }
    
    default int getMaxConnections(ConfigHandler<String, String> config, String name,
                                  int defaultValue) {
     // ...
    }
    
    default int getTTL(ConfigHandler<String, String> config, int defaultValue) {
     // ...
    }
    
    default int getTTL(ConfigHandler<String, String> config, String name, int defaultValue) {
      // ...
    }
    
    default int getMaxPerRoute(ConfigHandler<String, String> config, int defaultValue) {
      // ...
    }
    
    default int getMaxPerRoute(ConfigHandler<String, String> config, String name, int defaultValue) {
      // ...
    }
    
    default int getSocketTimeout(ConfigHandler<String, String> config, int defaultValue) {
      // ...
    }
    
    default int getSocketTimeout(ConfigHandler<String, String> config, String name,
                                 int defaultValue) {
     // ...
    }
    
    default String buildConfigKey(String baseName, String name) {
      // ...
    }
}
```

#### ProviderWriter

The **ProviderWriter** is designed to create writer providers. These will be able to write a **JsonObject** to datasource.

```java
package io.inugami.api.providers;
public interface ProviderWriter {
    void write(JsonObject data);
}
```

#### SpiConfigurable

The **SpiConfigurable** is used mainly for metrics management.
However, it can be used to mark SPI implementation how required access to the configuration.

```java
package io.inugami.api.spi;
public interface SpiConfigurable {
    
    default String grabConfig(String key, ConfigHandler<String, String> configuration) {
        // ...
    }
}
```

### Inugami monitoring

#### BootstrapMonitoringSpi

The monitoring context require to be initialized and has a shutdown process.
The **BootstrapMonitoringSpi** allow to materialize this lifecycle.

```java
package io.inugami.api.monitoring;
public interface BootstrapMonitoringSpi {
    void startup();
    void shutdown();
}
```

#### GenericMonitoringModel

This **GenericMonitoringModel** is designed to define the generic monitoring model.

```java
package io.inugami.api.monitoring.models;

public interface GenericMonitoringModel extends JsonObject{
    String getAsset();
    String getEnvironment() ;
    String getInstanceName() ;
    String getInstanceNumber();
    String getCounterType();
    String getDevice() ;
    String getCallType();
    String getService() ;
    String getSubService() ;
    String getValueType();
    String getTimeUnit() ;
    Date getDate();
    long getTime() ;
    String getErrorCode() ;
    String getErrorType();
    GraphiteNumber getValue();
    String getPath();
    String getData();
    String getNonTemporalHash();
}
```

#### MonitoringFilterInterceptor

In Java application we can uses request filters. But on JavaEE or Spring (or other) it's not the same approach.
The **MonitoringFilterInterceptor** is designed to unify the filter principle.

```java
package io.inugami.api.monitoring.interceptors;

public interface MonitoringFilterInterceptor extends NamedSpi, MonitoringInitializer {
    MonitoringFilterInterceptor buildInstance(ConfigHandler<String, String> configuration);
    
    default List<GenericMonitoringModel> onBegin(ResquestData request) {
        return null;
    }
    
    default List<GenericMonitoringModel> onDone(ResquestData request,
                                                ResponseData response,
                                                ErrorResult error) {
        return null;
    }
    
}
```

#### MonitoringInitializer

To be able to initialize the monitoring context, Inugami required a specific interface to invoke this phase.

```java
package io.inugami.api.monitoring;
public interface MonitoringInitializer {
    default void initialize() {
    }
}
```

#### MonitoringLoaderSpi

The monitoring context has a specific configuration file. To be able to load it, Inugami required a specific interface.

```java
package io.inugami.api.monitoring;
public interface MonitoringLoaderSpi {
    Monitoring load();
}
```
#### MonitoringSender

The **MonitoringSender** interface allows to create monitoring sender provider.

```java
package io.inugami.api.monitoring.senders;
public interface MonitoringSender extends NamedSpi {
    
    MonitoringSender buildInstance(ConfigHandler<String, String> configuration);
    
    void process(List<GenericMonitoringModel> data) throws MonitoringSenderException;
    
    default void shutdown() {}
}
```

#### MonitoringSensor

The **MonitoringSensor** interface allows to create monitoring sensor provider.

```java
package io.inugami.api.monitoring.sensors;
public interface MonitoringSensor extends NamedSpi {
    
    MonitoringSensor buildInstance(long interval,
                                   String query,
                                   ConfigHandler<String, String> configuration);
    
    long getInterval();
    List<GenericMonitoringModel> process();
    default void shutdown() {
    }   
}
```



## Loggers  

### io.inugami.api.loggers.Loggers.class
The *Loggers.class* is made to classify loggers.
In all projects, it's very important to be able to identify the responsibility of each loggers.

Inugami uses *SLF4* loggers, and define some generic categories.

You can found as category :

- `Loggers.ALERTING` : Allow to trace all application alerts
- `Loggers.ALERTS_EVENT` : Specific logs for inugami alerts mechanism. It will trace alert event definition
- `Loggers.ALERTS_SENDER` : Specific logs for inugami alerts mechanism. It will trace alert senders logs
- `Loggers.APPLICATION` : Allow to trace main application logs
- `Loggers.CACHE` : Allow to trace relative cache logs
- `Loggers.CHRONOLOG` : Chronolog is made for monitor application performance
- `Loggers.CONFIG` : All configuration issue can be trace with the CONFIG log.
- `Loggers.DEBUG` : Generic logs for developers
- `Loggers.EVENTS` : Inugami specific logs to trace events processing
- `Loggers.EVENTSLOG` : Inugami specific logs to trace events processing
- `Loggers.HANDLER` : Inugami specific logs to trace events handler processing
- `Loggers.HEALTH` : Allow to trace application health status changes 
- `Loggers.INIT` : This log is use for bootstrap process
- `Loggers.IO` : IO log is made for trace all basic input/output logs (like when your application read file or write file)
- `Loggers.IOLOG` : One of most important logs, the IOLOG will trace all incoming and outgoing requests on your application
- `Loggers.JAVA_SCRIPT` : Inugami is able to use javascript engine on alert process. In this case, when the javascript `console` is use, all logs will be trace in `Loggers.JAVA_SCRIPT`
- `Loggers.KPI` : Use for trace business metrics
- `Loggers.METRICS` : Generic metrics logger
- `Loggers.PARTNERLOG` : One of most important logs. It look like IOLOG but for all external calls from your application
- `Loggers.PLUGINS` : Inugami is made for be contributed with plugin. This logs is able to trace information about plugins
- `Loggers.PROCESSOR` : Inugami processors are made to compute incoming data. This logs allow to trace generic information about concerned processor
- `Loggers.PROVIDER` : Inugami provider allow to retrieve data from datasource (graphite, elastic search, ...). Corresponding logs should be trace in this log
- `Loggers.REST` : Deprecated category, it's similar than IOLOG
- `Loggers.SCRIPTS` : This category is made to trace scripts executions information. 
- `Loggers.SECURITY` : All security issue should be trace in this logs
- `Loggers.SSE` : Inugami use SSE protocol to send data to fronts. This logs allow to trace SSE information
- `Loggers.SSELOG` : Use in same use case than `Loggers.SSE` but to trace sent data.
- `Loggers.SYSTEM` : this category is made to trace major system issue (like too many threads using, memory leak, ....)
- `Loggers.TASK` : This category is made to trace scheduled task execution process
- `Loggers.XLLOG` : The most important log, on each major issue a specific XLLOG will be produced. Your Ops team members should observe this one to resolve as fast as possible the infrastructure issue.

*Most important logs are :*

- `Loggers.XLLOG` : exploitation error
- `Loggers.IOLOG` : all incoming / outgoing request
- `Loggers.PARTNERLOG` : all calls to external webservice
- `Loggers.SECURITY` : security issue detected

## Exception management

### Generic Inugami exception types 

Inugami have two main exceptions :

- *CheckedException* : represents all checked exceptions. All of these should be signed on your methods
- *UncheckedException* : represents a *RuntimeException*. No signature required on your methods and can be used as contract programming.

Both contains a ErrorCode field, and implements the interface *ExceptionWithErrorCode*.


Form these exceptions we have two exceptions children :

- `TechnicalException` : extends from *CheckedException*
- `FatalException` : extends from *UncheckedException*

#### Exceptions 

- `ConnectorBadDataException`             : extends from *ConnectorException*
- `ConnectorBadGatewayException`          : extends from *ConnectorRetryableException*
- `ConnectorBadPayloadException`          : extends from *ConnectorException*
- `ConnectorBadRequestException`          : extends from *ConnectorException*
- `ConnectorBadUrException`               : extends from *ConnectorException*
- `ConnectorException`                    : extends from *TechnicalException*. It's designed to represent all HTTTP connector error
- `ConnectorFatalException`               : extends from *RuntimeException*
- `ConnectorForbiddenException`           : extends from *ConnectorException*
- `ConnectorGatewayTimeoutException`      : extends from *ConnectorRetryableException* 
- `ConnectorInternalErrorException`       : extends from *ConnectorException*
- `ConnectorMarshallingException`         : extends from *ConnectorException*
- `ConnectorNoReadableException`          : extends from *ConnectorException*
- `ConnectorNonSerializableBodyException` : extends from *ConnectorException*
- `ConnectorNotFoundException`            : extends from *ConnectorException*
- `ConnectorNotImplementedException`      : extends from *ConnectorException*
- `ConnectorRetryableException`           : extends from *ConnectorException*
- `ConnectorServiceUnavailablException`   : extends from *ConnectorRetryableException*
- `ConnectorUnauthorizedException`        : extends from *ConnectorException*
- `ConnectorUndefinedCallException`       : extends from *ConnectorException*
- `EventProcessException`                 : extends from *TechnicalException*
- `HandlerException`                      : extends from *TechnicalException*
- `MappingException`                      : extends from *TechnicalException*
- `NotYetImplementedException`            : extends from *FatalException*
- `ProcessingRunningException`            : extends from *FatalException*
- `ProcessorException`                    : extends from *FatalException*
- `ProviderException`                     : extends from *FatalException*
- `RenderingException`                    : extends from *TechnicalException*
- `StrategyException`                     : extends from *TechnicalException*

### ErrorCode

On all applications errors can occur. It is important to be able to identify them with precision. 
In java application we can use specific exception types to identify all errors. However, in many 
case, there is no fallback process. The best way is to allow the exception to propagate and 
have an error handler to intercept it.

To do that in Inugami we have the ErrorCode approach. It's a basic Java interface allow to defining a semantic error code. This error code should provide different information, such as :
- the message
- the http status
- error category
- ...


```java
package io.inugami.api.exceptions;
public interface ErrorCode {


    public ErrorCode getCurrentErrorCode();

    default int getStatusCode() {
        return getCurrentErrorCode() ## null ? 500 : getCurrentErrorCode().getStatusCode();
    }


    default String getErrorCode() {
        return getCurrentErrorCode() ## null ? "undefine" : getCurrentErrorCode().getErrorCode();
    }


    default String getMessage() {
        return getCurrentErrorCode() ## null ? "error" : getCurrentErrorCode().getMessage();
    }


    default String getMessageDetail() {
        return getCurrentErrorCode() ## null ? null : getCurrentErrorCode().getMessageDetail();
    }

    default boolean isExploitationError() {
        return getCurrentErrorCode() ## null ? false : getCurrentErrorCode().isExploitationError();
    }

    default String getErrorType() {
        return getCurrentErrorCode() ## null ? "technical" : getCurrentErrorCode().getErrorType();
    }


    default String getPayload() {
        return getCurrentErrorCode() ## null ? null : getCurrentErrorCode().getPayload();
    }


    default boolean isRollbackRequire() {
        return getCurrentErrorCode() ## null ? false : getCurrentErrorCode().isRollbackRequire();
    }

    default boolean isRetryable() {
        return getCurrentErrorCode() ## null ? false : getCurrentErrorCode().isRetryable();
    }

    default BiConsumer<String, Exception> getErrorHandler() {
        return getCurrentErrorCode() ## null ? null : getCurrentErrorCode().getErrorHandler();
    }

    default ErrorCode addDetail(String detail, Object... values) {
        return toBuilder().addMessageDetail(detail, values).build();
    }
    
    default String getCategory() {
        return getCurrentErrorCode() ## null ? null : getCurrentErrorCode().getCategory();
    }


    default DefaultErrorCode.DefaultErrorCodeBuilder toBuilder() {
        DefaultErrorCode.DefaultErrorCodeBuilder builder # null;
        if (getCurrentErrorCode() ## null) {
            builder # DefaultErrorCode.fromErrorCode(DefaultErrorCode.buildUndefineError());
        }
        else {
            builder # DefaultErrorCode.fromErrorCode(getCurrentErrorCode());
        }
        return builder;
    }

}
```

This interface is designed to works with Java enumerations :


```java
import static io.inugami.api.exceptions.DefaultErrorCode.newBuilder;

public enum CustomerError implements ErrorCode {
    CUSTOMER_ID_IS_REQUIRED(newBuilder()
                 .errorCode("CUST-1")
                 .statusCode(400)
                 .message("customer's id is required")
                 .category("customer")
                 .errorTypeFunctional()
                 ),

    CUSTOMER_NOT_ALLOWS(newBuilder()
                 .errorCode("CUST-2")
                 .statusCode(403)
                 .message("customer isn't allows to execute this function")
                 .category("customer")
                 .errorTypeSecurity()
                 ),

    ERROR_ON_SAVING_CUSTOMER(newBuilder()
                .errorCode("CUST-2")
                .statusCode(500)
                .message("unable to save customer")
                .category("customer")
                )
    ;

    private ErrorCode errorCode;

    private CustomerError(DefaultErrorCode.DefaultErrorCodeBuilder errorBuilder) {
        errorCode # errorBuilder.build();
    }

    @Override
    public ErrorCode getCurrentErrorCode() {
        return errorCode;
    }
}
```

With enumerations, you can easily define multiple exception types.
This approach is designed to works with the Asserts service.


```java
public Customer getCustomerById(Long id){
    Asserts.notNull(CustomerError.CUSTOMER_ID_IS_REQUIRED, id);
}
```

The Asserts class will produce a *RuntimeException* if the condition isn't valid. 

Asserts class methods :

```java
package io.inugami.api.exceptions;

@NoArgsConstructor(access # AccessLevel.PRIVATE)
public class Asserts {
    
    // ```````````````````````````````````````
    // IS TRUE
    // ```````````````````````````````````````
    public static void isTrue(boolean expression) {
        // ...
    }

    public static void isTrue(String message,
                              boolean expression) {
        // ...
    }

    public static void isTrue(ErrorCode errorCode,
                              boolean expression) {
        // ...
    }

    // ```````````````````````````````````````
    // IS FALSE
    // ```````````````````````````````````````
    public static void isFalse(boolean expression) {
        // ...
    }

    public static void isFalse(String message,
                               boolean expression) {
        // ...
    }

    public static void isFalse(ErrorCode errorCode,
                               boolean expression) {
        // ...
    }

    // ```````````````````````````````````````
    // IS NULL
    // ```````````````````````````````````````
    public static void isNull(Object... objects) {
        // ...
    }

    public static void isNull(String message,
                              Object... values) {
        // ...
    }

    public static void isNull(ErrorCode errorCode,
                              Object... values) {
        // ...
    }

    // ```````````````````````````````````````
    // NOT NULL
    // ```````````````````````````````````````
    public static void notNull(Object... objects) {
        // ...
    }

    public static void notNull(String message,
                               Object... values) {
        // ...
    }

    public static void notNull(ErrorCode errorCode,
                               Object... values) {
        // ...
    }

    // ```````````````````````````````````````
    // NOT EMPTY
    // ```````````````````````````````````````
    public static void notEmpty(String message,
                                String value) {
        // ...
    }

    public static void notEmpty(ErrorCode errorCode,
                                String value) {
        // ...
    }

    public static boolean checkIsBlank(String value) {
        // ...
    }

    public static void notEmpty(String message,
                                Collection<?> value) {
        // ...
    }

    public static void notEmpty(ErrorCode errorCode,
                                Collection<?> value) {
        // ...
    }

    public static void notEmpty(String message,
                                Map<?, ?> value) {
        // ...
    }

    public static void notEmpty(ErrorCode errorCode,
                                Map<?, ?> value) {
        // ...
    }


    // ```````````````````````````````````````
    // EQUALS
    // ```````````````````````````````````````
    public static void equalsObj(Object ref,
                                 Object value) {
        // ...
    }

    public static void equalsObj(String message,
                                 Object ref,
                                 Object value) {
        // ...
    }

    public static void equalsObj(ErrorCode errorCode,
                                 Object ref,
                                 Object value) {
        // ...
    }
}
```


## Warning management

The warning mechanism works on same principal as the *ErrorCode*.
You can find an interface *Warning* that represents a warning code.



```java
package io.inugami.api.exceptions;
public interface Warning {
    Warning getCurrentWaring();

    default String getWarningCode() {
        return getCurrentWaring() ## null ? "warn" : getCurrentWaring().getWarningCode();
    }

    default String getMessage() {
        return getCurrentWaring() ## null ? null : getCurrentWaring().getMessage();
    }

    default String getMessageDetail() {
        return getCurrentWaring() ## null ? null : getCurrentWaring().getMessageDetail();
    }

    default String getWarningType() {
        return getCurrentWaring() ## null ? "functional" : getCurrentWaring().getWarningType();
    }

    default Warning addDetail(String detail, Object... values) {
        return toBuilder().addMessageDetail(detail, values).build();
    }
    
    default String getCategory() {
        return getCurrentWaring() ## null ? null : getCurrentWaring().getCategory();
    }

    default DefaultWarning.DefaultWarningBuilder toBuilder() {
        DefaultWarning.DefaultWarningBuilder  builder # null;
        if ( getCurrentWaring() ## null) {
            builder # DefaultWarning.builder();
        }
        else {
            builder # DefaultWarning.fromWarningCode(getCurrentWaring());
        }
        return builder;
    }
}
```

The warning management is a little more complex than error code.
The IOLOG management can easily manage your error code, but for the warning
it depends of you implementation. The warning code should be presents in the 
server response. We can't intercept incoming and outgoing requests to manage this
use case. 

To do that we need a warning context who is able to store the warning code during the
execution. Just before sending the response, the warning context push all warning code in the server response. 

The class *WarningContext* is store in a *ThreadLocal*. All requests on server are represented by a new thread. A local thread is a value attached to current thread.


*Example*



```java
import io.inugami.api.exceptions.DefaultWarning;

public enum MyWarningCode implements implements Warning {
    APP_ENDPOINT_DEPRECATED(
            DefaultWarning.builder()
                            .warningCode("WARN-1")
                            .message("endpoint is deprecated")
                            .warningType("business")
    );

    private Warning warningCode;

    private MyWarningCode(DefaultWarning.DefaultWarningBuilder builder) {
        this.warningCode # builder.build();
    }

    @Override
    public Warning getCurrentWaring() {
        return warningCode;
    }
}


public class MyEndpoint{

    public void process(){
        WarningContext.getInstance()
                      .addWarnings(MyWarningCode.APP_ENDPOINT_DEPRECATED);
    }
}
```


## SPI 

SPI (service provider interface) is the principal technology used in Inugami.
This approach exists since Java 6. SPI allows build a minimal dependencies injections.
All SPI implementations required an Java interface. 

To references all implementation, a text plain file should be presents in */META-INF/services/{{interface.full.name}}*. This file will contains only a list of implementations names.

For example :

We defined the fallowing interface :

```java
import io.inugami.acme;

public interface MySpiService{
    void process();
}
```

And we have two implementations :

```java
import io.inugami.acme.implementations;

public class MySpiServiceDefault implements MySpiService{
    public void process(){
        // do something ...
    }
}

public class MySpiServiceFallback implements MySpiService{
    public void process(){
        // do something ...
    }
}
```

Both implementations should be declared in */META-INF/services/io.inugami.acme.MySpiService* :

```
io.inugami.acme.implementations.MySpiServiceDefault
io.inugami.acme.implementations.MySpiServiceFallback
```

Now we can retrieve couple implementation by using *SpiLoader* service :


```java
public class SomeService{
    private static List<MySpiService> INSTANCES # SpiLoader.INSTANCE.loadSpiService(MySpiService.class);

    public void processOnAllSpiImplementation(){
        for(MySpiService instance : INSTANCES){
            instance.process();
        }
    }
}
```


*SpiLoader* service have different methods :


```java
package io.inugami.api.spi;

public class SpiLoader {
    public static SpiLoader INSTANCE # new SpiLoader();

    public synchronized <T> List<T> loadSpiService(Class<?> type) {
        // ...
    }

    public synchronized <T> T loadSpiSingleService(Class<?> type) {
        // ...
    }

    public synchronized <T> List<T> loadSpiService(Class<?> type, T defaultImplementation) {
        // ...
    }

    public synchronized <T> List<T> loadSpiServicesWithDefault(Class<?> type, T defaultImplementation) {
        // ...
    }

    public synchronized <T> T loadSpiServiceByPriority(Class<?> type, T defaultImplementation) {
        // ...
    }

    public synchronized <T> List<T> loadSpiServicesByPriority(Class<?> type) {
        // ...
    }

    public synchronized <T> T loadSpiSingleServicesByPriority(Class<?> type) {
        // ...
    }

    public synchronized <T> List<T> loadSpiServicesByPriority(Class<?> type, T defaultImplementation) {
        // ...
    }

    public <T> T loadSpiService(String name, Class<?> type) {
        // ...
    }

    public synchronized <T> T loadSpiService(String name, Class<?> type, boolean mandatory) {
        // ...
    }
}
```

### SPI by priority

If you need to sorts your SPI implementations, you can annotated your implementation with `SpiPriority` or `javax.annotation.Priority` annotation :


```java
import io.inugami.acme.implementations;

@SpiPriority(1)
public class MySpiServiceDefault implements MySpiService{
    public void process(){
        // do something ...
    }
}

@SpiPriority(10)
public class MySpiServiceFallback implements MySpiService{
    public void process(){
        // do something ...
    }
}
```

Higher is the value, most your implementation will be important.



```java
public class SomeService{
    private static List<MySpiService> INSTANCES # SpiLoader.INSTANCE.loadSpiServicesByPriority(MySpiService.class);

    public void processOnAllSpiImplementation(){
        // 0 - MySpiServiceFallback
        // 1 - MySpiServiceDefault

        for(MySpiService instance : INSTANCES){
            instance.process();
        }
    }
}
```

## Tools

### AnnotationTools
The **AnnotationTools** is a collection of tools to search annotation and invoke methods

```java
@NoArgsConstructor(access = AccessLevel.PRIVATE)
public final class AnnotationTools {

    public static Annotation searchAnnotation(Annotation[] annotations, String... names) {
        // ...
    }
    
    public static Method searchMethod(Annotation annotation, String method) {
        // ...
    }
    
    public static <T> T invoke(Method method, Object object, Object... params) {
        // ...
    }
    
    public static String resolveNamed(Object object) {
        // ...
    }
    
}
```


### ConsoleColors
The **ConsoleColors** is a collection of tools to draw information in console and manage text color.

```java
@NoArgsConstructor(access = AccessLevel.PRIVATE)
public final class ConsoleColors {

public static final String RESET     = "\033[0m";
    public static final String CLEAR_ALL = "\033c";

    // Regular Colors
    public static final String BLACK  = "\033[0;30m";
    public static final String RED    = "\033[0;31m";
    public static final String GREEN  = "\033[0;32m";
    public static final String YELLOW = "\033[0;33m";
    public static final String BLUE   = "\033[0;34m";
    public static final String PURPLE = "\033[0;35m";
    public static final String CYAN   = "\033[0;36m";
    public static final String WHITE  = "\033[0;37m";

    // Bold
    public static final String BLACK_BOLD  = "\033[1;30m";
    public static final String RED_BOLD    = "\033[1;31m";
    public static final String GREEN_BOLD  = "\033[1;32m";
    public static final String YELLOW_BOLD = "\033[1;33m";
    public static final String BLUE_BOLD   = "\033[1;34m";
    public static final String PURPLE_BOLD = "\033[1;35m";
    public static final String CYAN_BOLD   = "\033[1;36m";
    public static final String WHITE_BOLD  = "\033[1;37m";

    // Underline
    public static final String BLACK_UNDERLINED  = "\033[4;30m";
    public static final String RED_UNDERLINED    = "\033[4;31m";
    public static final String GREEN_UNDERLINED  = "\033[4;32m";
    public static final String YELLOW_UNDERLINED = "\033[4;33m";
    public static final String BLUE_UNDERLINED   = "\033[4;34m";
    public static final String PURPLE_UNDERLINED = "\033[4;35m";
    public static final String CYAN_UNDERLINED   = "\033[4;36m";
    public static final String WHITE_UNDERLINED  = "\033[4;37m";

    // Background
    public static final String BLACK_BACKGROUND  = "\033[40m";
    public static final String RED_BACKGROUND    = "\033[41m";
    public static final String GREEN_BACKGROUND  = "\033[42m";
    public static final String YELLOW_BACKGROUND = "\033[43m";
    public static final String BLUE_BACKGROUND   = "\033[44m";
    public static final String PURPLE_BACKGROUND = "\033[45m";
    public static final String CYAN_BACKGROUND   = "\033[46m";
    public static final String WHITE_BACKGROUND  = "\033[47m";

    // High Intensity
    public static final String BLACK_BRIGHT  = "\033[0;90m";
    public static final String RED_BRIGHT    = "\033[0;91m";
    public static final String GREEN_BRIGHT  = "\033[0;92m";
    public static final String YELLOW_BRIGHT = "\033[0;93m";
    public static final String BLUE_BRIGHT   = "\033[0;94m";
    public static final String PURPLE_BRIGHT = "\033[0;95m";
    public static final String CYAN_BRIGHT   = "\033[0;96m";
    public static final String WHITE_BRIGHT  = "\033[0;97m";

    // Bold High Intensity
    public static final String BLACK_BOLD_BRIGHT  = "\033[1;90m";
    public static final String RED_BOLD_BRIGHT    = "\033[1;91m";
    public static final String GREEN_BOLD_BRIGHT  = "\033[1;92m";
    public static final String YELLOW_BOLD_BRIGHT = "\033[1;93m";
    public static final String BLUE_BOLD_BRIGHT   = "\033[1;94m";
    public static final String PURPLE_BOLD_BRIGHT = "\033[1;95m";
    public static final String CYAN_BOLD_BRIGHT   = "\033[1;96m";
    public static final String WHITE_BOLD_BRIGHT  = "\033[1;97m";

    // High Intensity backgrounds
    public static final String BLACK_BACKGROUND_BRIGHT  = "\033[0;100m";
    public static final String RED_BACKGROUND_BRIGHT    = "\033[0;101m";
    public static final String GREEN_BACKGROUND_BRIGHT  = "\033[0;102m";
    public static final String YELLOW_BACKGROUND_BRIGHT = "\033[0;103m";
    public static final String BLUE_BACKGROUND_BRIGHT   = "\033[0;104m";
    public static final String PURPLE_BACKGROUND_BRIGHT = "\033[0;105m";
    public static final String CYAN_BACKGROUND_BRIGHT   = "\033[0;106m";
    public static final String WHITE_BACKGROUND_BRIGHT  = "\033[0;107m";

    public enum State {
        ERROR,
        WARN,
        SUCCESS,
        UNDEFINE
    }


    public static String renderState(final State state) {
        // ...
    }

    public static String renderState(final State state, final String message) {
        // ...
    }


    public static String createLine(final String deco, final int size) {
        // ...
    }
}
```


### Hex

The **Hex** is a collection of methods to encode values as Hexadecimal value.


```java
@NoArgsConstructor(access = AccessLevel.PRIVATE)
public class Hex {
   
    public static String encodeHexString(final byte[] data) {
        // ...
    }
    public static char[] encodeHex(final byte[] data) {
        // ...
    }
    public static char[] encodeHex(final byte[] data, final boolean toLowerCase) {
        // ...
    }
}
```

### StringTools

The **StringTools** is a collection of methods to clean String values.

```java
@NoArgsConstructor(access = AccessLevel.PRIVATE)
public final class StringTools {

    public static String replaceAll(final Pattern regex, final String data, final String replacement) {
        // ...
    }
    
    public static String convertToAscii(final String value) {
        // ...
    }
    
    public static boolean containsChars(final String value, final String specialChar) {
            // ...
    }
}

```


### JsonBuilder

Json Serializer like **Jackson** is powerful. However, it consume lot of resources and has not enoughs performance in massive Json generation.
The **JsonBuilder** is a basic solution but extremely efficient to generate JSON. 
It use a **StringBuilder** to generate the Json.
It has different method to help the json generation.


```java
package io.inugami.api.models;
public class JsonBuilder {
    public static final char    SEPARATOR_CHAR = ',';
    public static final String  VALUE_NULL     = "null";
    public static final String  SPACE = " ";
    private final StringBuilder buffer         = new StringBuilder();
    
    
    public <E extends JsonBuilder>  E returnInstance() {
        return (E)this;
    }
    
    public <E extends JsonBuilder>  E writeFunction(final String name, final String... params) {
        //...
    }
    
    public <E extends JsonBuilder>  E addReturnKeyword() {
        buffer.append("return ");
        return returnInstance();
    }
    
    public <E extends JsonBuilder>  E openObject() {
        buffer.append("{");
        return returnInstance();
    }
    
    public <E extends JsonBuilder>  E closeObject() {
        buffer.append("}");
        return returnInstance();
    }
    
    public <E extends JsonBuilder>  E openList() {
        buffer.append('[');
        return returnInstance();
    }
    
    public <E extends JsonBuilder>  E closeList() {
        buffer.append(']');
        return returnInstance();
    }
    
    public <E extends JsonBuilder>  E openTuple() {
        buffer.append("(");
        return returnInstance();
    }
    
    public <E extends JsonBuilder>  E closeTuple() {
        buffer.append(")");
        return returnInstance();
    }
    
    public <E extends JsonBuilder>  E openComment() {
        buffer.append("/*");
        return returnInstance();
    }
    
    public <E extends JsonBuilder>  E closeComment() {
        buffer.append("*/");
        return returnInstance();
    }
    
    public <E extends JsonBuilder>  E addField(final String name) {
        valueQuot(name);
        buffer.append(':');
        return returnInstance();
    }
    
    public <E extends JsonBuilder>  E write(final Object value) {
        buffer.append(value);
        return returnInstance();
    }
    
    public <E extends JsonBuilder>  E write(final boolean value) {
        buffer.append(value ? "true" : "false");
        return returnInstance();
    }
    
    public <E extends JsonBuilder>  E write(final byte value) {
        buffer.append(value);
        return returnInstance();
    }
    
    public <E extends JsonBuilder>  E write(final short value) {
        buffer.append(value);
        return returnInstance();
    }
    
    public <E extends JsonBuilder>  E write(final int value) {
        buffer.append(value);
        return returnInstance();
    }
    
    public <E extends JsonBuilder>  E write(final long value) {
        buffer.append(value);
        return returnInstance();
    }
    
    public <E extends JsonBuilder>  E write(final float value) {
        buffer.append(value);
        return returnInstance();
    }
    
    public <E extends JsonBuilder>  E write(final double value) {
        buffer.append(value);
        return returnInstance();
    }

    public  <E extends JsonBuilder>  E  writeSpace() {
        return writeSpace(1);
    }
    public  <E extends JsonBuilder>  E  writeSpace(final int size) {
        if(size>0){
            for(int i=size-1; i>=0; i--){
                write(SPACE);
            }
        }
        return returnInstance();
    }
    private <E extends JsonBuilder>  E writeParam(final String key, final String value) {
        buffer.append('"');
        buffer.append(key);
        buffer.append('"');
        buffer.append(':');
        buffer.append('"');
        buffer.append(value);
        buffer.append('"');
        
        return returnInstance();
    }
    
    public <E extends JsonBuilder>  E valueQuot(final Object value) {
        if (value == null) {
            valueNull();
        }
        else {
            buffer.append("\"");
            buffer.append(value);
            buffer.append("\"");
        }
        return returnInstance();
    }
    
    public <E extends JsonBuilder>  E valueNull() {
        buffer.append(VALUE_NULL);
        return returnInstance();
    }
    
    public <E extends JsonBuilder>  E addLine() {
        buffer.append("\n");
        return returnInstance();
    }
    
    public <E extends JsonBuilder>  E addSeparator() {
        buffer.append(SEPARATOR_CHAR);
        return returnInstance();
    }
    
    public <E extends JsonBuilder>  E addEndLine() {
        buffer.append(";\n");
        return returnInstance();
    }
    

    
    public <E extends JsonBuilder>  E writeListString(final List<String> values) {
        // ...
    }
    
    public <E extends JsonBuilder>  E line() {
        buffer.append('\n');
        return returnInstance();
    }
    
    public <E extends JsonBuilder>  E tab() {
        buffer.append('\t');
        return returnInstance();
    }
    
    public JsonBuilder writeListJsonObject(final List<? extends JsonObject> values) {
        //...
    }
    
    public JsonObject toJsonObject() {
        return new Json(toString());
    }
    
    public StringBuilder append(final Object value) {
        return buffer.append(value);
    }
    
    public StringBuilder append(final String value) {
        return buffer.append(value);
    }
    
    public StringBuilder append(final StringBuffer value) {
        return buffer.append(value);
    }
    
    public StringBuilder append(final CharSequence value) {
        return buffer.append(value);
    }
    
    public StringBuilder append(final CharSequence value, final int start, final int end) {
        return buffer.append(value, start, end);
    }
    
    public StringBuilder append(final char... str) {
        return buffer.append(str);
    }
    
    public StringBuilder append(final char[] str, final int offset, final int len) {
        return buffer.append(str, offset, len);
    }
    
    public StringBuilder append(final boolean value) {
        return buffer.append(value);
    }
    
    public StringBuilder append(final char value) {
        return buffer.append(value);
    }
    
    public StringBuilder append(final int value) {
        return buffer.append(value);
    }
    
    public StringBuilder append(final long value) {
        return buffer.append(value);
    }
    
    public StringBuilder append(final float value) {
        return buffer.append(value);
    }
    
    public StringBuilder append(final double value) {
        return buffer.append(value);
    }
    
    @Override
    public String toString() {
        return buffer.toString();
    }
    
  
    public void clear() {
        buffer.setLength(0);
        buffer.trimToSize();
    }
}
```


Basicaly if we need to generate the fallowing Json : 

```json
{
    "name":"Joe",
    "tags":[
        "JAVA", "API"
    ]
}

```

With JsonBuilder we should write : 
```java
final JsonBuilder json = new JsonBuilder();

json.openObject();
json.writeParam("name","Joe").addSeparator();
json.addField("tags").writeListString(List.of("JAVA", "API"))
json.closeObject();

```




### Tuple<K, V> 

In many case we need to have a key-value object.
The class **Tuple<K, V> ** is designed for this aspect.

```java
package io.inugami.api.models;
public class Tuple<K, V> {
    
    private transient final K key;
    private transient final V value;
    
    public Tuple(final K key, final V value) {
        //...
    }
    
    @Override
    public int hashCode() {
        // ...
    }
    
    @Override
    public boolean equals(final Object obj) {
        // ...
    }
    
    @Override
    public String toString() {
        // ...
    }
    
    public K getKey() {
        return key;
    }
    
    public V getValue() {
        return value;
    }
}

```

### Chrono

The **Chrono** is a basic class to measure time duration. 


```java
package io.inugami.api.models.tools;
public class Chrono implements Serializable {

    
    private long              startTime;
    
    private long              startTimeMs;
    
    private long              stopTime;
    
    private long              stopTimeMs;
    
    private boolean           running          = false;
    

    public Chrono() {
        // ...
    }
    
    protected Chrono(long startTime, long stopTime) {
        // ...
    }
    
    private Chrono(long startTime,
                   long startTimeMs,
                   long stopTime,
                   long stopTimeMs,
                   boolean running) {
        // ...
    }
    
    public static Chrono startChrono() {
        return new Chrono().start();
    }
    
    public Chrono start() {
        startTime = System.nanoTime();
        startTimeMs = System.currentTimeMillis();
        running = true;
        return this;
    }
    
    public Chrono stop() {
        stopTime = System.nanoTime();
        stopTimeMs = System.currentTimeMillis();
        running = false;
        return this;
    }
    
    public Chrono snapshot() {
        if (running) {
            stopTime = System.nanoTime();
        }
        return this;
    }
    
    @Override
    public int hashCode() {
        // ...
    }
    
    @Override
    public boolean equals(final Object obj) {
        // ...
    }
    
    @Override
    public String toString() {
       // ...
    }
    
    public Chrono cloneObj() {
        return new Chrono(startTime, startTimeMs, stopTime, stopTimeMs, running);
    }
    

    public long getDelais() {
        return stopTime == -1 ? -1 : stopTime - startTime;
    }
    
    public long getDelaisInMillis() {
        return getDelais() / 1000000;
    }
    
    public long getStartTime() {
        return startTime;
    }
    
    public long getStopTime() {
        return stopTime;
    }
    
    public boolean isRunning() {
        return running;
    }
    
    public void setRunning(final boolean running) {
        this.running = running;
    }
    
    public long getStartTimeMs() {
        return startTimeMs;
    }
    
    public long getStopTimeMs() {
        return stopTimeMs;
    }
    
}
```


### BlockingQueue<T>

The **BlockingQueue<T>** extends from **java.util.concurrent.LinkedBlockingQueue<E>**.
The **BlockingQueue<T>** has an additional method to retrieve all data (`pollAll()`)

```java
public class BlockingQueue<T> extends LinkedBlockingQueue<T> {
    public List<T> pollAll() {
        // ...
    }
}

```
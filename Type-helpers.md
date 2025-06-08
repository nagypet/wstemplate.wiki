Contents:
<!-- TOC -->
  * [ListUtils](#listutils)
  * [LocalDateTimeUtils](#localdatetimeutils)
  * [LongUtils](#longutils)
  * [MapUtils](#maputils)
  * [OffsetDateTimeUtils](#offsetdatetimeutils)
  * [ResponseEntityUtils](#responseentityutils)
<!-- TOC -->

## ListUtils
**Dependencies**: `spvitamin-core`

```java
public final class ListUtils
{
    public static <T> T last(List<T> list);
    public static int size(List<?> list);
}
```

## LocalDateTimeUtils
**Dependencies**: `spvitamin-core`

```java
public final class LocalDateTimeUtils
{
    public static String format(LocalDateTime timestamp);
    public static String format(OffsetDateTime timestamp);
    public static String format(Date date);

    /**
     * @return {@link DateTimeFormatter} yyyy-mm-dd hh:mm:ss formátummal,
     * ahogy az adatbázis szereti
     */
    public static DateTimeFormatter getDateTimeFormatter();
    public static LocalDateTime getLocalDateTimeFromMillis(long millis);
    public static LocalDateTime fromDate(Date date);
}
```


## LongUtils
**Dependencies**: `spvitamin-core`

```java

public final class LongUtils
{
    public static boolean equals(final Long l1, final Long l2);
    public static boolean equals(final BigInteger bi, final Long l);
    public static boolean equals(final Long l, final BigInteger bi);
    public static int compare(final Long l1, final Long l2, final boolean nullIsLess);
    public static int compare(final Long l1, final Long l2);
    public static int compare(final Long l, final BigInteger bi, final boolean nullIsLess);
    public static int compare(final Long l, final BigInteger bi);
    public static int compare(final BigInteger bi, final Long l, final boolean nullIsLess);
    public static int compare(final BigInteger bi, final Long l);
    public static int compare(final BigInteger bi1, final BigInteger bi2, final boolean nullIsLess);
    public static int compare(final BigInteger bi1, final BigInteger bi2);
    public static boolean isBlank(Long l);
    public static boolean isNotBlank(Long l);
    public static long get(Long l);
    public static Long parse(String text);
}
```

## MapUtils
**Dependencies**: `spvitamin-core`

To create a `Map` from a `Collection`.

```java
public final class MapUtils
{
    public static <K, V> Map<K, V> toMap(Collection<V> collection, Function<V, K> keySupplier);
}
```

## OffsetDateTimeUtils

**Dependencies**: `spvitamin-json-time`

To convert a string in any possible time format to `OffsetDateTime`.

```java
public final class OffsetDateTimeUtils
{
    public static OffsetDateTime fromLocalDateTime(LocalDateTime localDateTime);
    public static OffsetDateTime fromLocalDate(LocalDate localDate);
    public static OffsetDateTime fromDate(Date date);
    public static OffsetDateTime fromTimestamp(Timestamp timestamp);
    public static OffsetDateTime fromString(String dateAsString);
    private static <T> T tryConvertFromString(String dateAsString, Class<T> clazz);
}
```

## ResponseEntityUtils

**Dependencies**: `spvitamin-spring-general`.

To get the body easily from a `ResponseEntity`, we can use the `ResponseEntityUtils` class like this:

```java
ResponseClass = ResponseEntityUtils.get(responseEntity);
```

```java
public final class ResponseEntityUtils
{
    public static <T> T get(ResponseEntity<T> responseEntity)
    {
        if (responseEntity != null && responseEntity.hasBody())
        {
            return responseEntity.getBody();
        }

        throw new IllegalStateException("Invalid http response!");
    }
}
```

When we write a Comparator we have to consider null values. One way is to write every time the same code for every Comparator, but an alternative is to decorate your Comparator with the NullCheckComparator. How to do this is show as next. Lets say we have a LocaleComparator that compares Locale object.


```java
public class LocaleComparator implements Comparator<Locale>
{

	/**
	 * Factory method to create a new {@link LocaleComparator} object.
	 *
	 * @return the new {@link LocaleComparator} object
	 */
	public static Comparator<Locale> of()
	{
		return LocaleComparator.of(false);
	}

	/**
	 * Factory method to create a new {@link LocaleComparator} object.
	 *
	 * @param nullIsGreaterThan
	 *            the flag that specifies if null objects is greater than non null objects.
	 * @return the new {@link LocaleComparator} object
	 */
	public static Comparator<Locale> of(boolean nullIsGreaterThan)
	{
		return NullCheckComparator.<Locale> of(new LocaleComparator(), nullIsGreaterThan);
	}

	public int compare(Locale o1, Locale o2)
	{
		return o1.toString().compareTo(o2.toString());
	}

}
```

We can now decorate that LocaleComparator like this:

```java


import java.util.Comparator;
import de.alpharogroup.comparators.NullCheckComparator;
...
Comparator<Locale> localeComparator = NullCheckComparator
.<Locale> of(new LocaleComparator());

```
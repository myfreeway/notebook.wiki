JedisTemplate 源码分析--模板方法设计模式+泛型编程
--------------------
对代码做了简化，突出主题

JedisTemplate是公司前辈封装的一个redis包里的一个类，其实可以在很多地方看到类似的封装，并不复杂的类，这里借这个类分享一下写代码的技巧--简洁优雅。

在这里能看到：

1. 通过嵌套类减少文件数量
1. 模板方法设计模式如何减少重复代码
1. 泛型的写法，让你少些类和方法的利器
1. 最重要的！！！怎么提高码代码功力的方法----有基础后，读优秀源码，吸收模仿，最后随心所欲的写。千万别止步于使用别人的代码，难道你就不想品味

```java

/**
 * 提供对Redis常用命令的封装，支持pipeline模式
 */
public class JedisStandAloneTemplate extends JedisTemplate {

	private static Logger logger = LoggerFactory.getLogger(JedisStandAloneTemplate.class);

	private JedisPool jedisPool;

	public JedisStandAloneTemplate(JedisPool jedisPool) {
		this.jedisPool = jedisPool;
	}

	/**
	 * Callback interface for template.
	 */
	 // ==笔记1== 嵌套接口类，通常用于回调，放在内部能有效减少文件数量，降低阅读障碍，而且主要是内部使用。
	 // ==笔记2== 这里只是定义接口，通常配合模板方法使用。
	 //       使用时，new一个某种功能（get/del）的匿名实现类作为参数传入模板方法。
	public interface JedisAction<T> {
		// ==笔记3== jedis作为参数，有模板方法提供，作为一种资源，无需定义一个类属性。
		T action(Jedis jedis);
	}

	/**
	 * Callback interface for template without result.
	 */
	public interface JedisActionNoResult {
		void action(Jedis jedis);
	}

	/**
	 * Execute with a call back action with result.
	 */
	 // ==笔记4== 模板方法。通常用于消除冗余代码，每个jedis调用都会涉及get连接，释放连接，异常处理。
	 //       唯一不同的地方是action，做的业务操作不同。
	 // ==笔记5== so我们把此业务操作抽象成一个接口，所有的具体业务操作类实现此接口。
	 //       为了简化代码，我们使用匿名实现类。为了简化使用，我们在此类暴露出使用优化的方法（get/del）
	 // ==笔记6== 在此对外方法中，调用模板方法，new一个匿名实现类作为入参，传入模板方法，最终就像模板那样。
	 //       所有的公共操作都是一样的，只有具体的业务操作被替换了。
	 // ==笔记7== 虽然看起来很好了，但是action接口返回值类型是变化的，可能是String Boolean，我们不能定义很多action接口，
	 //         所以这时要引入泛型编程<T>。接口类是泛型接口interface JedisAction<T>，
	 //         模板方法是泛型方法<T> T execute(JedisAction<T> jedisAction)。这里的<T>是限定符。
	public <T> T execute(JedisAction<T> jedisAction) throws JedisException {
		Jedis jedis = null;
		try {
			jedis = jedisPool.getResource();
			return jedisAction.action(jedis);
		} catch (JedisException e) {
			throw e;
		} finally {
			closeResource(jedis);
		}
	}

	/**
	 * Return the internal JedisPool.
	 */
	public JedisPool getJedisPool() {
		return jedisPool;
	}

	protected void closeResource(Jedis jedis) {
		try {
			if (jedis != null) {
				jedis.close();
			}
		} catch (Exception e) {
			logger.error("return back jedis failed, will fore close the jedis.", e);
			JedisUtils.destroyJedis(jedis);
		}

	}

	/**
	 * Remove the specified keys. If a given key does not exist no operation is performed for this key.
	 * 
	 * return false if one of the key is not exist.
	 */
	@Override
	public Boolean del(final String... keys) {
		return execute(new JedisAction<Boolean>() {

			@Override
			public Boolean action(Jedis jedis) {
				return jedis.del(keys) == keys.length ? true : false;
			}
		});
	}

	/**
	 * Get the value of the specified key. If the key does not exist null is returned. If the value stored at key is not
	 * a string an error is returned because GET can only handle string values.
	 */
	@Override
	public String get(final String key) {
		return execute(new JedisAction<String>() {

			@Override
			public String action(Jedis jedis) {
				return jedis.get(key);
			}
		});
	}

	/**
	 * Get the value of the specified key as Long.If the key does not exist null is returned.
	 */
	@Override
	public Long getAsLong(final String key) {
		String result = get(key);
		return result != null ? Long.valueOf(result) : null;
	}

	/**
	 * Get the value of the specified key as Integer.If the key does not exist null is returned.
	 */
	@Override
	public Integer getAsInt(final String key) {
		String result = get(key);
		return result != null ? Integer.valueOf(result) : null;
	}

}

```

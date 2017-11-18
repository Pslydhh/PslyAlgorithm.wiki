<pre><code>package com.psly;

import java.lang.reflect.Field;
import java.util.concurrent.CountDownLatch;

import sun.misc.Unsafe;

public class WaitFreeAtomic {
	public final static int N = 10;
	public final static int MAX = 5;
	
	public static void main(String[] args) {
		final CountDownLatch latch = new CountDownLatch(1);
		for(int i = 0; i < N; ++i) {
			threadObjs[i] = new ThreadObj(true, 0, i);
			states[i] = new StateObj(6);
			int i_ = i;
			new Thread(){
				public void run(){
					try {
						latch.await();
					} catch (InterruptedException e) {
						// TODO Auto-generated catch block
						e.printStackTrace();
					}
					
					for(int j = 0; j < 10; ++j)
						System.out.println(syncFetchAndAddOne(i_));
				}
			}.start();
		}
		
		latch.countDown();
	}
	
	static volatile ValueObj valueObj = new ValueObj(0, null);

	final static ThreadObj getThreadObj(int i) {
		return (ThreadObj) UNSAFE.getObjectVolatile(threadObjs, ((long) i << ASHIFT) + ABASE);
	}

	final static void setThreadObj(int i, ThreadObj v) {
		UNSAFE.putObjectVolatile(threadObjs, ((long) i << ASHIFT) + ABASE, v);
	}
	
	final static boolean casThreadObj(int i, ThreadObj cmp, ThreadObj finish) {
		return UNSAFE.compareAndSwapObject(threadObjs, ((long) i << ASHIFT) + ABASE, cmp, finish);
	}
	
	final static ThreadObj[]  threadObjs= new ThreadObj[N];
	final static StateObj[] states = new StateObj[N];
	private static final sun.misc.Unsafe UNSAFE;
	//value
	private static final Object valueBase;
	private static final long valueObjOffset;
	//thread array
	private static final int _Obase;
	private static final int _Oscale;
	private static final long ABASE;
	private static final int ASHIFT;
	
	static {
		try {
			UNSAFE = UtilUnsafe.getUnsafe();
			valueObjOffset = UNSAFE.staticFieldOffset(WaitFreeAtomic.class.getDeclaredField("valueObj"));
			valueBase = UNSAFE.staticFieldBase(WaitFreeAtomic.class.getDeclaredField("valueObj"));

			_Obase = UNSAFE.arrayBaseOffset(ThreadObj[].class);
			_Oscale = UNSAFE.arrayIndexScale(ThreadObj[].class);
			ABASE = _Obase;
			if ((_Oscale & (_Oscale - 1)) != 0)
				throw new Error("data type scale not a power of two");
			ASHIFT = 31 - Integer.numberOfLeadingZeros(_Oscale);

		} catch (Exception e) {
			throw new Error(e);
		}
	}
	
	private static class ThreadObj {
		public ThreadObj(boolean isFinish, int value, int index) {
			super();
			this.isFinish = isFinish;
			this.value = value;
			this.index = index;
		}
		
		private boolean isFinish;
		private int value;
		private final int index;
	}
	
	private static class StateObj {
		public StateObj(int assistStep) {
			super();
			this.assistStep = assistStep;
			this.steps = 0;
			this.index = 0;
		}
		
		private int assistStep = 3;
		private int steps;
		private int index;
	}
	
	private static class ValueObj {
		private int value;
		private ThreadObj threadObj;
		public ValueObj(int value, ThreadObj threadObj) {
			super();
			this.value = value;
			this.threadObj = threadObj;
		}
		
	}
	
	
	public static int syncFetchAndAddOne(int index) {
		StateObj myState = states[index];
		if((++myState.steps) % myState.assistStep == 0){
		    int helpThread = myState.index;
		    ThreadObj myObj;
			while(!(myObj = getThreadObj(helpThread)).isFinish) {
				ValueObj valueObj_ = valueObj;
				ThreadObj threadObj;
				if((threadObj = valueObj_.threadObj) == null) {
					ValueObj obj2 = new ValueObj(valueObj_.value, myObj);
					if(UNSAFE.compareAndSwapObject(valueBase, valueObjOffset, valueObj_, obj2)) {
						if(!(myObj = getThreadObj(helpThread)).isFinish) {
							int value = valueObj_.value;
							ThreadObj finishObj = new ThreadObj(true, value, myObj.index);
							casThreadObj(myObj.index, myObj, finishObj);
						}
						if(obj2 == valueObj) {
							ValueObj obj3 = new ValueObj(obj2.value + 1, null);
							UNSAFE.compareAndSwapObject(valueBase, valueObjOffset, obj2, obj3);
						}
					}
				} else {
					if(!threadObj.isFinish) {
						int value = valueObj_.value;
						ThreadObj finishObj = new ThreadObj(true, value, threadObj.index);
						casThreadObj(threadObj.index, threadObj, finishObj);
					}
					if(valueObj_ == valueObj) {
						ValueObj obj2 = new ValueObj(valueObj_.value + 1, null);
						UNSAFE.compareAndSwapObject(valueBase, valueObjOffset, valueObj_, obj2);
					}
				}
			}
			ValueObj valueObj_ = valueObj;
			if(valueObj_.value == myObj.value) {
				ValueObj obj2 = new ValueObj(valueObj_.value + 1, null);
				UNSAFE.compareAndSwapObject(valueBase, valueObjOffset, valueObj_, obj2);
			}
			
		}
		int count = MAX;
		for(;;) {
			ValueObj valueObj_ = valueObj;
			ThreadObj threadObj;
			if((threadObj = valueObj_.threadObj) == null) {
				ValueObj obj2 = new ValueObj(valueObj_.value + 1, null);
				if(UNSAFE.compareAndSwapObject(valueBase, valueObjOffset, valueObj_, obj2))
					return valueObj_.value;
			} else {
				if(!threadObj.isFinish) {
					int value = valueObj_.value;
					ThreadObj finishObj = new ThreadObj(true, value, threadObj.index);
					casThreadObj(threadObj.index, threadObj, finishObj);
				}
				if(valueObj_ == valueObj) {
					ValueObj obj2 = new ValueObj(valueObj_.value + 1, null);
					UNSAFE.compareAndSwapObject(valueBase, valueObjOffset, valueObj_, obj2);
				}
			}
			if(--count == 0)
				break;
		}
		ThreadObj myObj = new ThreadObj(false, 0, index);
		setThreadObj(index, myObj);
		while(!(myObj = getThreadObj(index)).isFinish) {
			ValueObj valueObj_ = valueObj;
			ThreadObj threadObj;
			if((threadObj = valueObj_.threadObj) == null) {
				ValueObj obj2 = new ValueObj(valueObj_.value, myObj);
				if(UNSAFE.compareAndSwapObject(valueBase, valueObjOffset, valueObj_, obj2)) {
					if(!(myObj = getThreadObj(index)).isFinish) {
						int value = valueObj_.value;
						ThreadObj finishObj = new ThreadObj(true, value, myObj.index);
						casThreadObj(myObj.index, myObj, finishObj);
					}
					if(obj2 == valueObj) {
						ValueObj obj3 = new ValueObj(obj2.value + 1, null);
						UNSAFE.compareAndSwapObject(valueBase, valueObjOffset, obj2, obj3);
					}
				}
			} else {
				if(!threadObj.isFinish) {
					int value = valueObj_.value;
					ThreadObj finishObj = new ThreadObj(true, value, threadObj.index);
					casThreadObj(threadObj.index, threadObj, finishObj);
				}
				if(valueObj_ == valueObj) {
					ValueObj obj2 = new ValueObj(valueObj_.value + 1, null);
					UNSAFE.compareAndSwapObject(valueBase, valueObjOffset, valueObj_, obj2);
				}
			}
		}
		
		ValueObj valueObj_ = valueObj;
		if(valueObj_.value == myObj.value) {
			ValueObj obj2 = new ValueObj(valueObj_.value + 1, null);
			UNSAFE.compareAndSwapObject(valueBase, valueObjOffset, valueObj_, obj2);
		}
		
		return myObj.value;
	}
	
	private static class UtilUnsafe {
		private UtilUnsafe() {
		}

		/** Fetch the Unsafe. Use With Caution. */
		public static Unsafe getUnsafe() {
			if (UtilUnsafe.class.getClassLoader() == null)
				return Unsafe.getUnsafe();
			try {
				final Field fld = Unsafe.class.getDeclaredField("theUnsafe");
				fld.setAccessible(true);
				return (Unsafe) fld.get(UtilUnsafe.class);
			} catch (Exception e) {
				throw new RuntimeException("Could not obtain access to sun.misc.Unsafe", e);
			}
		}
	}
	
	
}
</code></pre>
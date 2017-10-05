<pre><code>
package org.psly.queues.tests;

import java.util.Random;
import java.util.concurrent.CountDownLatch;
import java.util.concurrent.atomic.AtomicInteger;

import org.psly.concurrent.WaitFreeQueueScan;

public class TestWaitFreeQueueScan {
	public static void main(String[] args) throws InterruptedException {
		WaitFreeQueueScan<String> queue = new WaitFreeQueueScan<String>();
		int NUM = 2000;
		AtomicInteger num = new AtomicInteger();
		long start = System.currentTimeMillis();
		
		CountDownLatch latch2 = new CountDownLatch(NUM);
		Random random = new Random();
		for (int i = 0; i < NUM; ++i) {
			new Thread() {
				public void run() {
					int count = 1000;
					for (;;) {
						String key = "zhouhui " + random.nextInt();
						queue.add(key);
						
						if (--count == 0) {
							latch2.countDown();
							return;
						}
					}
				}

				{
					start();
				}
			};
		}
		latch2.await();
//		queue.add("kkkkkkk");

		
	/*	for (int i = 0; i < NUM * NUM; ++i) 
			queue.add("");*/
		 
		System.out.println("add num:  " + queue.size() + " cost time: " + (System.currentTimeMillis() - start) + " millise");
		CountDownLatch latch = new CountDownLatch(NUM);
		start = System.currentTimeMillis();
		for (int i = 0; i < NUM; ++i) {
			new Thread() {
				public void run() {
					for (;;) {
						String obj = queue.poll();
		
						if (obj == null) {
							latch.countDown();
							return;
						}
						
						num.getAndIncrement();
					}
				}

				{
					start();
				}
			};
		}
		latch.await();
		System.out.println("poll num: " + num.get() + " cost time: " + (System.currentTimeMillis() - start) + " millise");

		System.out.println("\nenqPend:        " + queue.enqPend.get());
		System.out.println("enqNext:        " + queue.enqNext.get());
		System.out.println("enqTail:        " + queue.enqTail.get());

		System.out.println("\ndeqPend:        " + queue.deqPend.get());
		System.out.println("deqPend:        " + queue.deqNode.get());
		System.out.println("deqHead:        " + queue.deqHead.get());
		
		System.out.println("\ndeqNull:        " + queue.deqNull.get());
	}
}
</code></pre>
* LLC(Last Level Cache) should be created only once and wrapped by a std::shared_ptr. It is the synchronization point for all reads (for now, write-sync will be added later).
* Every thread needs to create its own CacheThreader object using the common LLC object's shared_ptr smart pointer.
* Now every thread can read the backing-store (file read, web download, whatever it is) freely

## Benchmark

```CPP
     #include "CpuBenchmarker.h"
     #include "LruClockCache.h"
     #include "DirectMappedCache.h"
     #include "CacheThreader.h"
     #include <atomic>
     #include <memory>
     #include <iostream>
     #include <whatever you can use as PARALLEL_FOR loop that can use 8 threads simultaneously>

    int main()
    {
		std::atomic<size_t> total =0;
		for(float benchmark=2;benchmark>=0.5f;benchmark*=0.97f)
		{
		  const int LLCsize=1024*128;

		  // randomly fill array
		  std::vector<int> backingStore(5000000);
			std::random_device rd;
			std::mt19937 rng(rd());
			std::uniform_real_distribution<float> rnd(0,5000000);
			for(int i=0;i<5000000;i++)
				backingStore[i]=rnd(rng);

		  auto LLC = std::make_shared<LruClockCache<int,int>>(LLCsize,
			[ & ](int key) {

			  return backingStore[key];
			},
			[ & ](int key, int value) {

			  backingStore[key] = value;
			});

		  const int L2size=LLCsize/4;
		  const int L1size=L2size/4; // L1 size has to be integer power of 2 !!!


			const size_t N=100*benchmark;
			const size_t repeat = 50/(benchmark*benchmark*benchmark*benchmark*benchmark);
			const int numThreads = 8;
			const size_t totalWork = repeat*N*N*numThreads;
			CpuBenchmarker bench(totalWork*sizeof(int),"image pixels = "+std::to_string(N)+"x"+std::to_string(N)+"="+std::to_string(N*N)+
					"   8 threads (LLC="+std::to_string(LLCsize)+
					", L2="+std::to_string(L2size)+
					" x"+std::to_string(numThreads)+", L1="+std::to_string(L1size)+" x"+std::to_string(numThreads)+")",totalWork);
			{

				PARALLEL_FOR(0,numThreads,k,
				{
						CacheThreader<LruClockCache,int,int> cache(LLC,L1size,L2size);
						size_t subTotal = 0;
						for(int m=0;m<repeat;m++)
							for(int j=0;j<N;j++)
								for(int i=0;i<N;i++)
								{
									subTotal +=cache.get(i+j*N);
								}

						total += subTotal;
				});

			}
		}
		std::cout<<"sum of random numbers:"<<total<<std::endl;
		return 0;
	}

	// direct-mapped cache
	if(false)
	{
		size_t readmiss = 0;
		size_t writemiss = 0;
		size_t read = 0;
		size_t write = 0;
		std::map<int,int> backingStore;
		DirectMappedCache<int,int> cache(1024*1024,
		    [ & ](int key) {
		      readmiss++;
		      return backingStore[key];
		    },
		    [ & ](int key, int value) {
		      writemiss++;
		      backingStore[key] = value;
		    });
		int nBench = 1000000;
		for(int j=0;j<100;j++)
		{
			size_t tot=0;

			{
				CpuBenchmarker bench(nBench*2*4,":",nBench*2);
				for(int i=0;i<nBench;i++)
				{
					read++;
					write++;
					cache.set(i,i*2);
					tot += cache.get(i);
				}
				//cache.flush();
			}
			std::cout<<tot<<std::endl;
			std::cout<<"read hit: "<<100*(read-readmiss)/(float)read<<"%"<<std::endl;
			std::cout<<"write hit: "<<100*(write-writemiss)/(float)write<<"%"<<std::endl;
		}
    }
```

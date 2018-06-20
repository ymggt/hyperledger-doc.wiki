# Abstract

The rise in popularity of permissioned blockchain platforms in recent time is significant.
> 최근에 허가형 블록 체인 플랫폼의 인기가 높아지고 있습니다

Hyperledger  Fabric  is one such permissioned blockchain platform and one of the Hyperledger projects hosted by the  Linux  Foundation  [13].
> Hyperledger Fabric은 허가형  블록 체인 플랫폼 중 하나이며 Linux Foundation에서 주관하는 Hyperledger 프로젝트 중 하나입니다  

The Fabric comprises of various components such as smart- contracts, endorsers, committers, validators, and orderers. 
> Fabric은 Smart-Contracts, endorsers, commiter, validators 및 orders와 같은 다양한 구성 요소로 구성됩니다

As the performance of blockchain platform is a major concern for enterprise applications, in this work, we perform a comprehensive empirical study to characterize the performance of Hyperledger Fabric and identify potential performance bottlenecks to gain a better understanding of the system.
> blockchain 플랫폼의 성능이 엔터프라이즈 애플리케이션의 주요 관심사이기 때문에, 본 연구에서는 Hyperledger fabric의 성능을 특성화하고 잠재적인 성능 병목지점을 파악하여 시스템을보다 잘 이해할 수있는 포괄적인 경험적 연구를 수행합니다

We follow a two-phased approach. In the first phase, our goal is to understand the impact of various configuration parameters such as block size, endorsement policy, channels, resource allocation, state database choice on the transaction throughput  & latency to provide various guidelines on configuring these parameters. 
> 우리는 다음 2가지를 목표로 연구를 수행한다. 첫번째는 성능에 영향을 미치는 다양한 요소인 Block size, endorsement policy, channels, resource allocation, 트랜잭션 처리량 및 지연시간을 고려한 state database 선택을 통해 Parameter 요소를 이해하는것 이다.

In addition, we also aim to identify performance bottlenecks and hotspots. We observed that (1) endorsement policy verification, (2) sequential policy validation of transactions in a block, and (3) state validation and commit (with CouchDB) were the three major bottlenecks.
> 다시 말하면, 우리는 성능 임계치와 그 지점을 파악하는 것을 목표로 합니다.

In the second phase, we focus on optimizing Hyperledger Fabric v1.0 based on our observations.
> 두번째는, 우리는 성능 임계치 및 그 지점을 파악하고 Hyperledger Fabric v1.0을 최적화하는 데 중점을 둡니다 

We introduced and studied various simple optimizations such as aggressive caching for endorsement policy verification in the cryptography component (3ximprovement in the performance) and parallelizing endorsement policy verification (7ximprovement). 
> 우리는 암/복호화 구성요소의 endorsement policy 확인을 위한 적극적인 Caching을 이용(3배 향상)과 병렬 endorsement policy 확인(7배 향상)등과 같은 다양한 간단한 최적화를 도입하고 연구했습니다.

Further, we enhanced and measured the effect of an existing bulk read/write optimization for CouchDB during state validation & commit phase (2.5x improvement). 
> 또한, 우리는 state 검증 및 commit단계 중 CouchDB에 대한 기존 대량 읽기 / 쓰기 최적화의 효과를 향상시키고 측정했습니다..(2.5배 향상)

By combining all three optimizations, we improved the overall throughput by 16× (i.e., from 140 tps to 2250 tps).
> 세 가지 최적화를 모두 결합하여 전체 처리량을 16 배 향상 시켰습니다(140tps -> 2250 tps)

# Abstract

The rise in popularity of permissioned blockchain platforms in recent time is significant.
> 최근에 허가형 블록 체인 플랫폼의 인기가 높아지고 있습니다

Hyperledger  Fabric  is one such permissioned blockchain platform and one of the Hyperledger projects hosted by the  Linux  Foundation  [13].
Hyperledger Fabric은 허가형  블록 체인 플랫폼 중 하나이며 Linux Foundation에서 주관하는 Hyperledger 프로젝트 중 하나입니다  

The Fabric comprises of various components such as smart- contracts, endorsers, committers, validators, and orderers. 
Fabric은 Smart-Contracts, endorsers, commiter, validators 및 orders와 같은 다양한 구성 요소로 구성됩니다

As the performance of blockchain platform is a major concern for enterprise applications, in this work, we perform a comprehensive empirical study to characterize the performance of Hyperledger Fabric and identify potential performance bottlenecks to gain a better understanding of the system.
blockchain 플랫폼의 성능이 엔터프라이즈 애플리케이션의 주요 관심사이기 때문에, 본 연구에서는 Hyperledger fabric의 성능을 특성화하고 잠재적인 성능 병목지점을 파악하여 시스템을보다 잘 이해할 수있는 포괄적인 경험적 연구를 수행합니다

We follow a two-phased approach. In the first phase, our goal is to understand the impact of various configuration parame-  ters such as block size, endorsement policy, channels, resource allocation, state database choice on the transaction throughput  & latency to provide various guidelines on configuring these parameters. 

In addition, we also aim to identify performance bottlenecks and hotspots. We observed that (1) endorsement policy verification, (2) sequential policy validation of transactions in a block, and (3) state validation and commit (with CouchDB) were the three major bottlenecks.

In the second phase, we focus on optimizing Hyperledger Fabric v1.0 based on our observations. 

We introduced and studied various simple optimizations such as aggressive caching for en- dorsement policy verification in the cryptography component (3ximprovement in the performance) and parallelizing endorsement policy verification (7ximprovement). 

Further, we enhanced and measured the effect of an existing bulk read/write optimization for CouchDB during state validation & commit phase (2.5xim- provement). 

By combining all three optimizations1, we improved the overall throughput by 16× (i.e., from 140 tps to 2250 tps).

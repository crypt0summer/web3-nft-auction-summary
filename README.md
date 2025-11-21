# Web3 NFT Auction & Staking Summary

> **Description**  
> This repository summarizes my work on two Web3 NFT services — Voiceverse NFT Auction and NFT Staking Lock-up.  
> I implemented 100% of the smart contracts, 25~30% of the frontend, designed the transaction UX, and built event-driven real-time UI flows.  
> This repository provides architecture descriptions, deployed contract links, service URLs, and key learnings.

---

## Projects Overview

이 레포는 Voiceverse에서 진행한 두 가지 Web3 프로젝트의 요약 문서입니다.

- English Auction 기반 NFT 경매 서비스 (FE 30% + Contract 100%)  
- NFT Staking Lock-up 서비스 (FE 25% + Contract 100%)

두 프로젝트 모두 MetaMask 기반 트랜잭션 흐름, Solidity 스마트컨트랙트 설계,  
이벤트 기반 실시간 UI 반영 구조를 중심으로 구현했습니다.

---

## Role & Contribution

| 구분 | 역할 |
|------|------|
| **Frontend** | 경매 FE 30%, Staking FE 25% |
| **Smart Contract** | Auction 100%, Staking 100% 단독 구현 |
| **UX 설계** | 트랜잭션 처리 흐름, 서명/검증 단계 UX, 오류 대응 |
| **통합** | 온체인 이벤트 → UI 실시간 반영 구조 구축 |
| **테스트** | Hardhat 기반 테스트, 엣지 케이스 검증 |

---

# 1) Voice Mask NFT Auction (English Auction)

### 🔗 Contract (Etherscan)
https://etherscan.io/address/0x2ca024ec0125771c5b8c51a4c9f104fce5733e5f#code

### 🔗 Live Service
https://www.voiceverse.com/ko/voicemask/auction

---

## 핵심 기능

### English Auction 스마트컨트랙트 구현 (Solidity)
- `createBid()` 입찰 로직
- 상위 입찰자 갱신
- 경매 종료 `pause()`
- 환불 처리
- 재진입 공격 방어
- 최소 입찰 증가폭 검증

### 10개 이벤트 설계 및 발행
프론트에서 구독하는 이벤트들:

- BidCreated  
- HighestBidIncreased  
- AuctionEnded  
- RefundIssued  
- AuctionPaused  
- 기타 시스템 이벤트 포함 총 10종  

### MetaMask 기반 트랜잭션 UX
- Pending → Checking → Confirmed  
- 서명/거부 UX  
- 오류 발생 시 빠른 피드백 처리  

### 실시간 경매 UI 업데이트
- 이벤트 기반 상태 반영  
- 경매 타이머/카운트다운 실시간 동기화  

---

# 2) NFT Staking (Lock-up) DApp

### 스마트컨트랙트 (Solidity)
- NFT Lock-up / Unlock  
- 기간 관리  
- 조건 검증  
- 재진입 공격 방어  

> 보상 지급 로직은 오프체인(DB) 기반이며  
> 온체인은 자산 Lock-up / Unlock 역할을 담당했습니다.

### MetaMask 연동 및 가드 처리
- 서명 요청 흐름 설계  
- 네트워크 변경 감지  
- chain mismatch 오류 처리  

### 실시간 상태 반영
- Staked  
- Unstaked  
- LockUpdated  
- 온체인 이벤트 기반 UI 자동 갱신  

---

# Architecture Overview
## Architecture Overview

<pre>
User (Browser)
    |
    v
MetaMask (Provider)
    |
    v
Frontend (React + ethers.js)
    |
    v
Smart Contracts (Solidity)
    |
    v
Blockchain Event Logs
    |
    v
Frontend listens to events
    |
    v
UI real-time update
</pre>


---

# Tech Stack

- **Smart Contract:** Solidity, Hardhat  
- **Frontend:** React, TypeScript(일부), ethers.js, Web3.js  
- **Network:** Ethereum Mainnet  
- **Tools:** MetaMask, Node.js  
- **Testing:** Hardhat test, event-driven test  

---

# Key Learnings

- 온체인 이벤트를 UI에 반영할 때 비동기·순서 정합성의 중요성  
- 거래성 트랜잭션 UX(대기/검증/확인) 설계 감각  
- 경매·락업 서비스에서 필요한 상태 기계(FSM) 사고방식  
- Gas 비용·보안·에러 처리 등 스마트컨트랙트 품질 요소  

---

# Author

**김세원 (Sewon Kim)**  
Frontend Engineer / Smart Contract Developer  
Email: realapril25@gmail.com  
GitHub: https://github.com/crypt0summer

---

# License

Documentation for portfolio purposes only.  
Smart contract codes are deployed and publicly verifiable via Etherscan.

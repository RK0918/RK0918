<h2 align="center">안녕하세요, 백엔드 개발자가 되기 위해 노력하는 RK0918입니다 </h2>

<p align="center">
  <b>Java · Spring Boot · JPA · AWS · Docker CI/CD</b> 기반으로<br />
  안전하고 유지보수하기 좋은 웹 서비스와 무중단 배포 인프라를 설계하고 구축합니다
</p>

<p align="center">
  <a href="https://cocomi.cloud">
    <img src="https://img.shields.io/badge/Live_Service-cocomi.cloud-2563EB?style=flat-square&logo=googlechrome&logoColor=white" alt="cocomi.cloud" />
  </a>
  <a href="mailto:ti9918@gmail.com">
    <img src="https://img.shields.io/badge/Email-ti9918@gmail.com-EA4335?style=flat-square&logo=gmail&logoColor=white" alt="Email" />
  </a>
</p>

---

### Tech Stack

**Backend & Security**
<p>
  <img src="https://img.shields.io/badge/Java-17-ED8B00?style=flat-square&logo=openjdk&logoColor=white" alt="Java 17" />
  <img src="https://img.shields.io/badge/Spring_Boot-3.5-6DB33F?style=flat-square&logo=springboot&logoColor=white" alt="Spring Boot" />
  <img src="https://img.shields.io/badge/Spring_Security-6-6DB33F?style=flat-square&logo=springsecurity&logoColor=white" alt="Spring Security" />
  <img src="https://img.shields.io/badge/Spring_Data_JPA-59666C?style=flat-square&logo=hibernate&logoColor=white" alt="JPA" />
  <img src="https://img.shields.io/badge/MySQL-8.4-4479A1?style=flat-square&logo=mysql&logoColor=white" alt="MySQL" />
  <img src="https://img.shields.io/badge/JUnit5_&_Mockito-25A162?style=flat-square&logo=junit5&logoColor=white" alt="JUnit5" />
</p>

**Infra & DevOps**
<p>
  <img src="https://img.shields.io/badge/AWS_EC2_%7C_RDS-FF9900?style=flat-square&logo=amazonaws&logoColor=white" alt="AWS" />
  <img src="https://img.shields.io/badge/Docker-2496ED?style=flat-square&logo=docker&logoColor=white" alt="Docker" />
  <img src="https://img.shields.io/badge/Nginx-009639?style=flat-square&logo=nginx&logoColor=white" alt="Nginx" />
  <img src="https://img.shields.io/badge/GitHub_Actions-2088FF?style=flat-square&logo=githubactions&logoColor=white" alt="GitHub Actions" />
  <img src="https://img.shields.io/badge/Linux_(Ubuntu)-E95420?style=flat-square&logo=ubuntu&logoColor=white" alt="Ubuntu" />
</p>

---

### Featured Project

#### ☁️ [COCOmi — Spring Boot JPA Community Platform](https://github.com/RK0918/Springboot-JPA-Blog)
> **Live**: [https://cocomi.cloud](https://cocomi.cloud)

- **인프라 & 무중단 배포**: AWS EC2(Ubuntu) + Private RDS(MySQL 8.4) + Docker + GHCR + GitHub Actions + Host Nginx Blue-Green(`8081`↔`8082`) & Certbot HTTPS 자동 갱신
- **보안 & 정합성**: Spring Security 6 RBAC(`/admin`) · 서버 측 IDOR `403` 방어 · OAuth 스푸핑 차단 · 카카오 OAuth 2.0 & `RestClient` Unlink · 탈퇴 시 `SET NULL` 익명화 · `ddl-auto: validate` 무중단 스키마 마이그레이션
- **커뮤니티 기능 & 성능**: 커스텀 멀티 게시판 · `BoardLike` 추천/인기글(N+1 배치 집계 · `ONLY_FULL_GROUP_BY` 회피) · 통합/닉네임 검색 · Quill 2 자동 이미지 압축 · `Notification` 구름 알림종 · **46개 자동화 테스트 통과**

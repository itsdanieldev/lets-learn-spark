# 스파크를 배워보자: 처음 배우는 Spark

분산 처리의 원리부터 DataFrame, Spark SQL, 성능 튜닝, 스트리밍, 머신러닝, 파이프라인 구축까지 PySpark로 직접 실행하며 배우는 한국어 교재입니다.

**읽기:** https://itsdanieldev.github.io/lets-learn-spark/

- 실행 구조, RDD, DataFrame, Spark SQL, 윈도 함수, 파티션과 셔플, 캐시, 실행 계획(Catalyst, AQE), 조인 전략, 구조적 스트리밍, MLlib까지 20장
- 실습 프로젝트 13장: 웹 로그 분석, 매출 리포트, 영화 평점, 배치 ETL, 세션·퍼널 분석, 데이터 품질 검사, 실시간 집계, ALS 추천, 리뷰 감성 분류, 튜닝, 그리고 테스트·증분 처리·오케스트레이션을 갖춘 배치 파이프라인 구축(3장)
- 장마다 개념 설명 → 핵심 정리 → 실습(노트북 셀 → 실제 실행 결과 → 해석) 순서
- 책에 실린 실행 결과와 오류는 모두 **Apache Spark 4.3.0(PySpark)**, Python 3.13에서 교재 데이터로 실제로 실행해서 얻은 것
- 실습 데이터는 교재 안에서 내려받는 make_data.py로 만듦(고정 seed라 누구나 같은 데이터)
- 설치 안내는 Windows(WSL), macOS, Linux별로 나뉘어 있음

Apache Spark, Spark, Apache는 Apache Software Foundation의 상표이며, 이 교재는 Apache Software Foundation과 관계없는 개인 교재입니다.

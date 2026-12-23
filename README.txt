📦 랜드리치 업데이트 (2026-12-23 ver3)

■ 클라이언트 (이 zip)  →  index.html + game.dat  (반드시 2개 같이 교체)
   - 상점 AI코인 구매:
       · 앱(AndroidBilling 있음) → 기존대로 Google Play 인앱결제 진행
       · 웹(앱 아님) → Play 스토어 설치 페이지로 연결
         (https://play.google.com/store/apps/details?id=vusana.game.landrich)
   - 설정 ▸ 이용약관 = "데이터 이용 안내 및 약관" 공시 5개 항목 + 최초 1회 동의
   - 암호화 키 land·vusana#v1 (로더+game.dat 한 쌍, 함께 배포)
   → wrangler pages 로 index.html + game.dat 함께 업로드

■ 서버  →  landrich.js  (채팅으로 따로 전달)
   - 실제 그 나라 회사(A그룹 31개국)만 유지, 나머지(프록시) 전부 삭제
     한국·미국·중국·일본·대만·독일·프랑스·네덜란드·영국·이탈리아·스페인·스위스·
     스웨덴·노르웨이·덴마크·핀란드·아일랜드·벨기에·호주·베트남·인도·터키·캐나다·
     멕시코·브라질·아르헨티나·콜롬비아·칠레·페루·남아공·이스라엘
   - 티커 없는 국가(삭제된 나머지·남극)는 스페셜코인 투자 슬롯에서 자동 제외
   → routes/landrich.js 교체 후 서버 재시작

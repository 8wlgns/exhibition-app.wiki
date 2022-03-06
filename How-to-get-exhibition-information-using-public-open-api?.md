- 한국문화정보원_공연전시정보조회서비스 : https://www.data.go.kr/data/15000120/openapi.do
  (회원가입 & 로그인 후 api 서비스 사용을 위한 신청이 필요합니다.)

- 분야별공연/전시목록조회 서비스URL : 
http://www.culture.go.kr/openapi/rest/publicperformancedisplays/realm?serviceKey=인코딩된서비스코드&sido='서울'&realmCode='D000'& from='20220305'&to='20220605'
  응답 예)

```
<response>
<comMsgHeader>
<RequestMsgID/>
<ResponseTime>2022-03-06 14:05:00.50</ResponseTime>
<ResponseMsgID/>
<SuccessYN>Y</SuccessYN>
<ReturnCode>00</ReturnCode>
<ErrMsg>NORMAL SERVICE.</ErrMsg>
</comMsgHeader>
<msgBody>
<totalCount>3</totalCount>
<cPage>1</cPage>
<rows>10</rows>
<realmCode>D000</realmCode>
<sido>서울</sido>
<from>20220305</from>
<to>20220605</to>
<sortStdr>1</sortStdr>
<perforList>
<seq>170058</seq>
<title>63빌딩 63아트 미술관 에릭요한슨</title>
<startDate>20210916</startDate>
<endDate>20220306</endDate>
<place>아쿠아플라넷63</place>
<realmName>미술</realmName>
<area>서울</area>
<thumbnail>http://www.culture.go.kr/upload/rdf/21/08/rdf_2021082715415950996.jpg</thumbnail>
<gpsX>126.93989972502868</gpsX>
<gpsY>37.519661537488574</gpsY>
</perforList>
</msgBody>
</response>
```

- 공연/전시상세정보조회 서비스URL : 
http://www.culture.go.kr/openapi/rest/publicperformancedisplays/d/?serviceKey=서비스코드&seq=170058
  응답 예)

```
<response>
<comMsgHeader>
<RequestMsgID/>
<ResponseTime>2022-03-06 14:35:16.3516</ResponseTime>
<ResponseMsgID/>
<SuccessYN>Y</SuccessYN>
<ReturnCode>00</ReturnCode>
<ErrMsg>NORMAL SERVICE.</ErrMsg>
</comMsgHeader>
<msgBody>
<seq>170058</seq>
<perforInfo>
<seq>170058</seq>
<title>63빌딩 63아트 미술관 에릭요한슨</title>
<startDate>20210916</startDate>
<endDate>20220306</endDate>
<place>아쿠아플라넷63</place>
<realmName>미술</realmName>
<area>서울</area>
<subTitle/>
<price>대인:15,000원, 소인: 11,000원</price>
<contents1/>
<contents2/>
<url>https://www.63art.co.kr/home/63ART/help/notice.do?pageNo=1&mode=&pmd=TOUR_BOARD_NVIEW&bt_no=2169&bt_view_yn=Y&bc_no=24&dt_order=1</url>
<phone>1833-7001</phone>
<imgUrl>http://www.culture.go.kr/upload/rdf/21/08/rdf_2021082715415950996.jpg</imgUrl>
<gpsX>126.93989972502868</gpsX>
<gpsY>37.519661537488574</gpsY>
<placeUrl>https://www.aquaplanet.co.kr/63/index.do</placeUrl>
<placeAddr>서울특별시 영등포구 63로 50 60층</placeAddr>
<placeSeq>6438</placeSeq>
</perforInfo>
</msgBody>
</response>
```
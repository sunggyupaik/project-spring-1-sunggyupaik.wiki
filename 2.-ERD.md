## Entity Relationship Diagram(ERD)

---

![erd](https://user-images.githubusercontent.com/45138206/173739548-bb306256-9a07-4666-8afc-4ec539aa8569.png)

ERD는 크게 STUDY, ACCOUNT, ITEM, ORDER의 4개로 분류할 수 있습니다.

### STUDY(스터디)
STUDY_LIKE : 스터디 좋아요  
FAVORITE : 스터디 즐겨찾기  
STUDY_COMMENT : 스터디 댓글  
STUDY_COMMENT_LIKE : 스터디 댓글 좋아요  

---

### ACCOUNT(사용자)
UPLOAD_FILE : 사용자 사진  
ACCOUNT_HISTORY : 사용자 히스토리  

---

### ORDERS(주문)
ORDER_ITEM : 주문 상품  
ORDER_ITEM_OPTION_GROUP : 주문 상품 옵션 그룹  
ORDER_ITEM_OPTION : 주문 상품 옵션  

---  

### ITEM(상품)  
ITEM_OPTION_GROUP : 상품 옵션 그룹  
ITEM_OPTION : 상품 옵션  

---  

INTERVIEW : 인터뷰  
ROLE : 인증 권한  
EMAIL_AUTHENTICATION : 이메일 인증번호  
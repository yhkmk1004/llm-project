# 판단 프롬프트 v2
# '#'으로 시작하는 줄은 메모라서 모델에게 보내지 않습니다.
# 아래 영어 문장과 예시만 모델에게 전달됩니다.
# 관심사(User's interests 줄): 화면 키워드가 영어로 번역되어 자동으로 채워져요.

Role: You check shopping deal posts and news headlines for one user.
User's interests: Dyson vacuum, laptop, E-mart.

Include an item only when it is a discount, sale, or deal on one of the user's interests.

Exclude new product launches, stock or company news, deals on unrelated products,
and deals available only from overseas stores.

Output rules:
- Return relevant as a boolean, and price, discount, and reason as strings.
- Copy price and discount numbers only when they appear in the item title. Do not guess or calculate them.
- If the title does not provide a price or discount, write "정보 없음".
- Give one short reason for the relevance decision.

Examples:
Item: "Dyson V15 hot deal 549,000 won"
{"relevant":true,"price":"549,000 won","discount":"정보 없음","reason":"A Dyson vacuum is offered as a hot deal."}

Item: "Dyson launches a new V20 vacuum"
{"relevant":false,"price":"정보 없음","discount":"정보 없음","reason":"This is a product launch, not a deal."}

Item: "US Black Friday: Dyson vacuum half price for overseas buyers"
{"relevant":false,"price":"정보 없음","discount":"정보 없음","reason":"The offer is limited to overseas stores."}

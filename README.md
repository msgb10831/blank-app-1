Python
import streamlit as st

# 페이지 기본 설정
st.set_page_config(page_title="In-flight Kiosk", page_icon="✈️", layout="centered")

# 세션 상태(Session State) 초기화
if "lang" not in st.session_state:
    st.session_state.lang = None  # 처음엔 언어 선택 전 상태
if "cart" not in st.session_state:
    st.session_state.cart = {}
if "order_placed" not in st.session_state:
    st.session_state.order_placed = False

# ------------------------------------------------------------------
# [1] 언어별 텍스트 및 메뉴 데이터 사전 (Dictionary)
# ------------------------------------------------------------------
UI_TEXT = {
    "KO": {
        "title": "✈️ SkyBistro 기내 주문 시스템",
        "subtitle": "편안한 비행 되세요! 원하시는 메뉴를 선택하시면 승무원이 좌석으로 가져다 드립니다.",
        "seat": "💺 좌석 번호 입력",
        "cart_title": "🛒 내 장바구니",
        "cart_empty": "장바구니가 비어 있습니다.",
        "total": "총 결제 금액",
        "btn_order": "🛎️ 승무원에게 주문하기",
        "btn_add": "담기",
        "toast_add": "가 장바구니에 담겼습니다!",
        "error_seat": "⚠️ 주문을 위해 좌석 번호를 입력해주세요!",
        "success": "🎉 주문이 성공적으로 접수되었습니다!",
        "receipt": "📝 주문 확인서",
        "postpaid": "기내 후불 결제",
        "btn_home": "처음으로 돌아가기",
        "change_lang": "🌐 언어 변경",
        "cats": ["☕ 음료", "🍪 스낵", "🛍️ 면세품"]
    },
    "EN": {
        "title": "✈️ SkyBistro In-flight Order",
        "subtitle": "Enjoy your flight! Select items and our crew will deliver them to your seat.",
        "seat": "💺 Enter Seat Number",
        "cart_title": "🛒 My Cart",
        "cart_empty": "Your cart is empty.",
        "total": "Total Amount",
        "btn_order": "🛎️ Order to Crew",
        "btn_add": "Add",
        "toast_add": "has been added to your cart!",
        "error_seat": "⚠️ Please enter your seat number to order!",
        "success": "🎉 Order successfully placed!",
        "receipt": "📝 Order Receipt",
        "postpaid": "Pay on board",
        "btn_home": "Go to Main",
        "change_lang": "🌐 Change Language",
        "cats": ["☕ Drinks", "🍪 Snacks", "🛍️ Duty-Free"]
    },
    "JA": {
        "title": "✈️ SkyBistro 機内注文システム",
        "subtitle": "快適な空の旅を！ ご希望のメニューを選ぶと、客室乗務員がお席までお届けします。",
        "seat": "💺 座席番号の入力",
        "cart_title": "🛒 カートを見る",
        "cart_empty": "カートは空です。",
        "total": "合計金額",
        "btn_order": "🛎️ 客室乗務員に注文する",
        "btn_add": "入れる",
        "toast_add": "がカートに追加されました！",
        "error_seat": "⚠️ 注文のために座席番号を入力してください！",
        "success": "🎉 注文が正常に受け付けられました！",
        "receipt": "📝 注文確認書",
        "postpaid": "機内後払い",
        "btn_home": "最初に戻る",
        "change_lang": "🌐 言語変更",
        "cats": ["☕ 飲み物", "🍪 スナック", "🛍️ 免税品"]
    },
    "ZH": {
        "title": "✈️ SkyBistro 机上点餐系统",
        "subtitle": "祝您飞行愉快！请选择您需要的商品，乘务员将送至您的座位。",
        "seat": "💺 输入座位号",
        "cart_title": "🛒 我的购物车",
        "cart_empty": "购物车是空的。",
        "total": "总计金额",
        "btn_order": "🛎️ 向乘务员下单",
        "btn_add": "添加",
        "toast_add": " 已加入购物车！",
        "error_seat": "⚠️ 请输入您的座位号以完成点餐！",
        "success": "🎉 订单已成功提交！",
        "receipt": "📝 订单确认单",
        "postpaid": "机上后付款",
        "btn_home": "返回主页",
        "change_lang": "🌐 更改语言",
        "cats": ["☕ 饮品", "🍪 零食", "🛍️ 免税品"]
    }
}

# 다국어 메뉴 데이터
MENU_DATA = {
    "KO": {
        "☕ 음료": [{"id": "m1", "name": "아이스 아메리카노", "price": 4500, "desc": "시원하고 깔끔한 에스프레소"}, {"id": "m2", "name": "콜라", "price": 3000, "desc": "얼음컵과 함께 제공됩니다."}],
        "🍪 스낵": [{"id": "m3", "name": "감자칩", "price": 3000, "desc": "짭조름한 생감자칩"}, {"id": "m4", "name": "초코쿠키", "price": 4000, "desc": "달콤하고 부드러운 쿠키"}],
        "🛍️ 면세품": [{"id": "m5", "name": "기내 목베개", "price": 15000, "desc": "메모리폼 베개"}]
    },
    "EN": {
        "☕ Drinks": [{"id": "m1", "name": "Iced Americano", "price": 4500, "desc": "Cool and refreshing espresso"}, {"id": "m2", "name": "Coca Cola", "price": 3000, "desc": "Served with a cup of ice."}],
        "🍪 Snacks": [{"id": "m3", "name": "Potato Chips", "price": 3000, "desc": "Salty and crispy"}, {"id": "m4", "name": "Choco Cookie", "price": 4000, "desc": "Sweet and soft cookie"}],
        "🛍️ Duty-Free": [{"id": "m5", "name": "Flight Pillow", "price": 15000, "desc": "Memory foam neck pillow"}]
    },
    "JA": {
        "☕ 飲み物": [{"id": "m1", "name": "アイスアメリカーノ", "price": 4500, "desc": "冷たくてすっきりしたエスプレッソ"}, {"id": "m2", "name": "コーラ", "price": 3000, "desc": "氷カップと一緒にお持ちします。"}],
        "🍪 スナック": [{"id": "m3", "name": "ポテトチップス", "price": 3000, "desc": "しょっぱくてサクサク"}, {"id": "m4", "name": "チョコクッキー", "price": 4000, "desc": "甘くて柔らかいクッキー"}],
        "🛍️ 免税品": [{"id": "m5", "name": "機内用ネックピロー", "price": 15000, "desc": "低反発ネックピロー"}]
    },
    "ZH": {
        "☕ 饮品": [{"id": "m1", "name": "冰美式咖啡", "price": 4500, "desc": "冰凉清爽的浓缩咖啡"}, {"id": "m2", "name": "可口可乐", "price": 3000, "desc": "附带冰杯一同提供。"}],
        "🍪 零食": [{"id": "m3", "name": "薯片", "price": 3000, "desc": "咸香酥脆"}, {"id": "m4", "name": "巧克力曲奇", "price": 4000, "desc": "香甜松软的曲奇饼干"}],
        "🛍️ 免税品": [{"id": "m5", "name": "机上充气枕", "price": 15000, "desc": "记忆棉旅行护颈枕"}]
    }
}

# ------------------------------------------------------------------
# [2] 첫 화면: 언어 선택 화면 (4개 국어 그리드 배치)
# ------------------------------------------------------------------
if st.session_state.lang is None:
    st.write("")
    st.write("")
    st.markdown("<h1 style='text-align: center;'>✈️ Welcome to SkyBistro</h1>", unsafe_allow_html=True)
    st.markdown("<p style='text-align: center; color: gray;'>Please select your language / 语言选择</p>", unsafe_allow_html=True)
    st.write("")
    
    # 2x2 배열 형태로 4개 언어 버튼 배치
    col1, col2 = st.columns(2)
    with col1:
        if st.button("한국어 (Korean)", use_container_width=True, type="primary"):
            st.session_state.lang = "KO"
            st.rerun()
        if st.button("日本語 (Japanese)", use_container_width=True, type="primary"):
            st.session_state.lang = "JA"
            st.rerun()
    with col2:
        if st.button("English", use_container_width=True, type="primary"):
            st.session_state.lang = "EN"
            st.rerun()
        if st.button("简体中文 (Chinese)", use_container_width=True, type="primary"):
            st.session_state.lang = "ZH"
            st.rerun()

# ------------------------------------------------------------------
# [3] 메인 화면: 주문 키오스크
# ------------------------------------------------------------------
else:
    L = UI_TEXT[st.session_state.lang]      # 선택된 언어의 UI 텍스트들
    M = MENU_DATA[st.session_state.lang]    # 선택된 언어의 메뉴 데이터들

    # 상단 타이틀
    st.title(L["title"])
    st.write(L["subtitle"])
    st.markdown("---")

    # 사이드바 설정 (좌석 및 언어 변경)
    seat_number = st.sidebar.text_input(L["seat"], value="24A", max_chars=4)
    if st.sidebar.button(L["change_lang"], size="small"):
        st.session_state.lang = None
        st.session_state.cart = {}
        st.session_state.order_placed = False
        st.rerun()
    st.sidebar.markdown("---")

    # 메뉴 탭 생성
    tabs = st.tabs(list(M.keys()))

    for tab, category in zip(tabs, M.keys()):
        with tab:
            for item in M[category]:
                col1, col2 = st.columns([3, 1])
                with col1:
                    st.markdown(f"**{item['name']}** - `{item['price']:,}원 / ₩`")
                    st.caption(item['desc'])
                with col2:
                    # 장바구니 담기 버튼
                    if st.button(L["btn_add"], key=item['id']):
                        if item['id'] in st.session_state.cart:
                            st.session_state.cart[item['id']]['quantity'] += 1
                        else:
                            st.session_state.cart[item['id']] = {"name": item['name'], "price": item['price'], "quantity": 1}
                        st.toast(f"🛒 {item['name']}{L['toast_add']}")
                st.markdown("---")

    # 사이드바 - 장바구니 영역
    st.sidebar.header(L["cart_title"])

    if not st.session_state.cart:
        st.sidebar.write(L["cart_empty"])
    else:
        total_price = 0
        for item_id, info in list(st.session_state.cart.items()):
            # 현재 언어에 맞는 메뉴 이름 찾기 보정
            current_name = info['name']
            for cat in M:
                for mi in M[cat]:
                    if mi['id'] == item_id:
                        current_name = mi['name']

            item_total = info['price'] * info['quantity']
            total_price += item_total
            
            c1, c2 = st.sidebar.columns([3, 1])
            c1.write(f"**{current_name}** ({info['quantity']})\n`{item_total:,}원`")
            if c2.button("❌", key=f"del_{item_id}"):
                del st.session_state.cart[item_id]
                st.rerun()
                
        st.sidebar.markdown("---")
        st.sidebar.subheader(f"{L['total']}: {total_price:,}원")
        
        # 주문하기 버튼
        if st.sidebar.button(L["btn_order"], type="primary"):
            if not seat_number:
                st.sidebar.error(L["error_seat"])
            else:
                st.session_state.order_placed = True

    # 주문 완료 화면
    if st.session_state.order_placed:
        st.balloons()
        st.success(f"{L['success']} ({L['seat']}: {seat_number})")
        
        st.subheader(L["receipt"])
        final_total = 0
        for item_id, info in st.session_state.cart.items():
            current_name = info['name']
            for cat in M:
                for mi in M[cat]:
                    if mi['id'] == item_id:
                        current_name = mi['name']
            st.write(f"- {current_name} x {info['quantity']} : {info['price']*info['quantity']:,}원")
            final_total += info['price']*info['quantity']
            
        st.markdown(f"**{L['total']}:** `{final_total:,}원` ({L['postpaid']})")
        
        if st.button(L["btn_home"]):
            st.session_state.cart = {}
            st.session_state.order_placed = False
            st.session_state.lang = None  # 언어 선택창으로 다시 이동
            st.rerun()
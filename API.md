## 目次
1. [店一覧取得](#getShops)
2. [店取得](#getShop)
  
  
<a id="getShops"></a>
## POST/GET /api/shops
登録された店一覧を取得する  
位置情報を用いる場合はPOSTでなければならない

### **パラメータ(json)**
#### limit
1回で取得する個数  
デフォルト: 20

#### page
何ページ目を取得するか  
デフォルト: 1

#### sort
検索結果のソート方法  
　0 登録順  
　1 店舗名前順  
　2 レビュー人気度  
　3 位置情報順  
デフォルト: 2

#### direction
検索結果のソート方向  
　0 降順(大きいものから小さい方へ)  
　1 昇順(小さいものから大きい方へ)  
デフォルト: 0

#### keyword
タグから絞り込むためのキーワード  
',' で区切ると OR検索になる  
デフォルト: ''

#### delivery
(公式の)宅配有りの店だけで絞り込むか  
　0 絞り込まない  
　1 絞り込む  
デフォルト: 0

#### thirdDelivery
(Uber等の)宅配有りの店だけで絞り込むか  
　0 絞り込まない  
　1 絞り込む  
デフォルト: 0

#### takeout
テイクアウト有りの店だけで絞り込むか  
　0 絞り込まない  
　1 絞り込む  
デフォルト: 0

#### 位置情報から検索する場合
下記パラメータをつける
- 緯度: latitude (必須)
- 経度: longitude (必須)
- 範囲km: range (任意 / デフォルト10km)

### **返り値**
    {
        currentPage: リクエストに使ったページ番号
        totalPage: hitCountをリクエストに使ったlimitで割ったもの
        hitCount: 絞り込みに一致した数
        shops: [
            {
                id: 店の管理番号
                name: 店舗名
                address: 住所
                latitude: 緯度
                longitude: 経度
                tel: 電話番号
                rating: 評価(小数)
                tag: カンマで区切ったタグ配列
                takeout: テイクアウト可否(true/false)
                firstDelivery: 宅配可否(true/false)
                thirdDelivery: 第三者宅配可否(true/false)
                orderUrl: 注文方法へのリンク
                siteUrl: 公式サイト等へのリンク
                imageUrl: 紹介画像へのリンク
                mapIframe: iframeによる埋め込みマップ
                extraInfo: その他の追加情報
                distance: 現在位置からの距離km (小数またはnull)
            }
        ]
    }

<a id="getShop"></a>
## GET /api/shops/<int: shopId>
登録された店一覧を取得する

### **パラメータ**
#### 現在位置からの距離も必要な場合
下記パラメータをつける
- 緯度: latitude (必須)
- 経度: longitude (必須)

### **返り値**
    {
        id: 店の管理番号
        name: 店舗名
        address: 住所
        latitude: 緯度
        longitude: 経度
        tel: 電話番号
        rating: 評価(小数)
        tag: カンマで区切ったタグ配列
        takeout: テイクアウト可否(true/false)
        firstDelivery: 宅配可否(true/false)
        thirdDelivery: 第三者宅配可否(true/false)
        orderUrl: 注文方法へのリンク
        siteUrl: 公式サイト等へのリンク
        imageUrl: 紹介画像へのリンク
        mapIframe: iframeによる埋め込みマップ
        extraInfo: その他の情報
        distance: 現在位置からの距離km (小数またはnull)
    }
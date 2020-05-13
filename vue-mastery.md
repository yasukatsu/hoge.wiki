## ほぅ。と思ったモノを列挙していく。

### Lesson 1. The Vue Instance

### Lesson 2. Attribute Binding
> We want an image to show up on our page, but we need it to be dynamic.

画像を表示するためには、動的である必要があるらしい。

> Since our src attribute is what pulls the image into this element, we’ll need data to be bound to src so that we can dynamically display an image based on the data at that time.

src属性は画像をこの要素に取り込むためのものであるので、データをsrcにバインドして、その時点のデータに基づいて画像を動的に表示できるようにする必要があるらしい。

`v-bind:` は `:` と省略して書ける。

`<img :src="image /"`の最後の`/`は終了タグを表しているぽい。別になくても良いぽいので付けてない。

`<a>`は anchor の略

### Lesson 3. Conditional Rendering
> An element with this directive on it will always be present in our DOM, but it will only be visible on the page if its condition is met. It will conditionally add or remove the CSS property display: none to the element.
This method is more performant than inserting and removing an element over and over with v-if / v-else.

`v-show`をもつ要素は常にDOMに存在するが、条件が満たされた場合にのみページに表示されます。表示されていなくても、CSSプロパティは`display: none `の状態で残っている。  
`v-if` / `v-else`よりもパフォーマンスは高いらしい。表示速度とかが早いんだと思う。

### Lesson 4. List Rendering
> When using `v-for` it is recommended to give each rendered element its own unique key.

`v-for`を使用する場合、レンダリングされた各要素に独自の一意のキーを与えることを推奨しているらしい。`:key="hoge.Id"`的な。

### Lesson 5. Event Handling
> We’ll use the `v-on` directive again, but this time we’ll use its shorthand `@` and listen for a mouseover event.

`v-on`ディレクティブは`@`と省略して書ける。

> Instead of writing out an anonymous function like `updateProduct: function(variantImage)`, we can use the ES6 shorthand and just say `updateProduct(variantImage)`. These are equivalent ways of saying the same thing.

`updateProduct: function(variantImage)`は`updateProduct(variantImage)`というふうに省略して書ける。

### Lesson 6. Class & Style Binding
Style Binding はこのような書き方になる。`:style="{ backgroundColor: variant.variantColor }"`  
cssなら`background-color`のところが`backgroundColor`になっているところを見るとキャメルケースに変更してかけば良いのか・・・？  

> You can bind an entire class object or array of classes to an element.

クラスオブジェクト全体またはクラスの配列を要素にバインドすることもできる。
```
<div :class="classObject"></div>
<div :class="[acctiveClass, errorClass]"></div>
```

### Lesson 5. Computed Properties
Computed properties はキャッシュされるため、アクセスするたびに再実行する必要のない操作では、非常に効率的。
アクションメソッドを逐一実行しなくても良い処理は`computed:`を活用した方が良さげ。
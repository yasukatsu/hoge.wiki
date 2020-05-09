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
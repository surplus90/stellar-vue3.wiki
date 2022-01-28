*공부하려고 내맘대로 번역 시작. 오역/의역 난무🙄*

(출처) https://www.vuemastery.com/courses/vue-3-essentials/why-the-composition-api/

# 왜 컴포지션 API 인가?
Vue3 컴포지션 API에 대해 약간의 혼동이 있었습니다. 하지만 이 레슨을 마치면 Vue2의 한계와 몇 가지 문제들을 어떻게 해결했는지 명확해 질 것입니다.

아래에 어쩌면 당신이 Vue2로 일하면서 만났을지 모르는, 세가지 한계점이 있습니다 :

* 당신의 컴포넌트가 커질수록 가독성이 떨어집니다.
* 코드 재사용성이 떨어집니다.
* 타입스크립트 지원이 제한적 입니다.

## 거대한 컴포넌트는 읽기 힘들고 그만큼 유지보수가 어려워 집니다.
이 문제를 풀기 위해 제품을 검색하는 컴포넌트를 생각해봅시다.

<img src="https://firebasestorage.googleapis.com/v0/b/vue-mastery.appspot.com/o/flamelink%2Fmedia%2F1570466230395_01-search-1.gif?alt=media&token=82d001ec-471e-4b3e-b57f-8599d15e52fd" width="40%">

이 컴포넌트의 코드는 아마 이렇게 보일거예요 :

<img src="https://firebasestorage.googleapis.com/v0/b/vue-mastery.appspot.com/o/flamelink%2Fmedia%2F1570466236547_02-old%20syntax.jpg?alt=media&token=a606626c-79ce-4426-8c45-8d27f1b1f7a0" width="20%">

우리가 정렬 기능도 추가하길 원한다면 이 컴포넌트의 코드는 이렇게 보이게 되겠죠 :

<img src="https://firebasestorage.googleapis.com/v0/b/vue-mastery.appspot.com/o/flamelink%2Fmedia%2F1570466246070_03-withsorting-1.jpg?alt=media&token=f41a096f-39cb-4af5-b985-cbd854b04183" width="20%">

뭐 그렇게 나쁘진 않아요. 우리가 검색 조건과 페이지네이션 기능들을 한 컴포넌트 안에 추가하기 전까지는요! 우리의 새로운 기능들은 우리의 모든 컴포넌트 옵션들에 나눠져서 파편이 될거예요. (components, props, data, computed, methods, and lifecycle methods). 만약 우리가 이걸 색깔별로 나타내면 코드 파편화가 얼마나 코드를 읽기 어렵게 만드는지 볼 수 있을 거예요.

<img src="https://firebasestorage.googleapis.com/v0/b/vue-mastery.appspot.com/o/flamelink%2Fmedia%2F1570466251996_04-logical-concerns.jpg?alt=media&token=da79b1b0-c956-4dae-aaa8-d22e67ec1714" width="20%">

당신이 생각한대로 (오른쪽 그림처럼) 만약 우리가 우리 기능들에 대한 코드를 합칠 수 있다면, 더 읽기 쉬워지고 유지보수도 쉬워질꺼예요. 그래서 만약 위 기능들을 컴포지션 API로 만든다면, 이렇게 보이게 되겠죠:

<img src="https://firebasestorage.googleapis.com/v0/b/vue-mastery.appspot.com/o/flamelink%2Fmedia%2F1570466257130_05-composition-setup.jpg?alt=media&token=3d7bccbf-7c5a-49aa-b885-bb974f71557e" width="20%">

setup() 메소드를 사용하기 위해, 새로운 Vue3의 컴포지션 API를 사용해야 해요. setup() 메소드 안에 들어갈 새로운 구문은 다음 레슨에서 배울거예요. 이 새로운 구문은 완전히 선택 사항이고, 기존에 컴포넌트를 작성하는 방법은 여전히 유효합니다.

근데, 이걸 처음봤을 때 저도 "잠깐만, 이거 그러면 setup 메소드에 코드 다 때려박는다는 소리 아니야?" 라고 생각했었어요.

아니니까 걱정마세요! 당신이 컴포지션 API로 만들어진 기능별로 컴포넌트를 정리할 때, setup 메소드에서 호출되는 함수들로 그룹화 할 수 있어요.

<img src="https://firebasestorage.googleapis.com/v0/b/vue-mastery.appspot.com/o/flamelink%2Fmedia%2F1570466262485_06-composition-functions.jpg?alt=media&token=b2daaec2-3c38-4d89-b259-16f50d0ebeb8" width="60%">

이제 우리 컴포넌트들이 논리적인 관심사 (또는 기능) 들을 통해서 구성 될 수 있어요. 그런데 이게 사용자 인터페이스가 더 적은 컴포넌트들로 구성된다는 뜻은 아니예요. 당신은 아직 좋은 컴포넌트 설계 패턴들로 당신의 어플리케이션을 구성할 수 있습니다.

<img src="https://firebasestorage.googleapis.com/v0/b/vue-mastery.appspot.com/o/flamelink%2Fmedia%2F1570466269664_07-comp-ui-not.jpg?alt=media&token=056ff2e2-8286-4169-9799-5d1436057cc7" width="60%">

이제 어떻게 컴포지션 API가 거대한 컴포넌트를 더 가독성 좋고 유지보수가 용이하도록 만드는지 보셨습니다. 다음 한계점으로 넘어갑시다!

## 컴포넌트들 간의 로직을 완벽하게 재사용할 수 있는 방법은 없습니다.

다른 컴포넌트들 간에 코드 재사용에 대해서, Vue2에 3가지 방법이 있었습니다. 그러나 각자 한계점이 있었습니다. 각각의 예시를 들어보도록 하죠.

먼저, Mixin 입니다.

<img src="https://firebasestorage.googleapis.com/v0/b/vue-mastery.appspot.com/o/flamelink%2Fmedia%2F1570466274710_08-mixins.jpg?alt=media&token=c3d5e797-d740-45b5-b16b-d4cd7deb854f" width="60%">

**장점**
* 믹스인은 기능별로 구성할 수 있습니다.

**단점**
* 충돌나기 쉽고, 이는 결국 프로퍼티명 충돌로 이어질 수 있어요.
* 믹스인들이 서로 어떻게 상호작용 하는지 관계가 불분명해요.
* 만약 내가 다른 컴포넌트들에서 사용하기 위해 믹스인을 구성하면 재사용이 쉽지 않아요.

This last item leads us to take a look at Mixin Factories, which are functions that return a customized version of a Mixin.

As you can see above, Mixin Factories allow us to customize the Mixins by sending in a configuration. Now we can configure this code to use across multiple components.

The good

Easily reusable now that we can configure the code.
We have more explicit relationships of how our Mixins interact.
The not so good

Namespacing requires strong conventions and discipline.
We still have implicit property additions, meaning we have to look inside the Mixin to figure out what properties it exposes.
There’s no instance access at runtime, so Mixin factories can’t be dynamically generated.
Luckily, there’s one more solution that can often be the most useful, Scoped Slots:


The good

Addresses just about every downside of Mixins.
The not so good

Your configuration ends up in your template, which ideally should only contain what we want to render.
They increases indentation in your template, which can decrease readability.
Exposed properties are only available in the template.
Since we’re using 3 components instead of 1, it’s a bit less performant.
So as you can see, each solution has limitations. Vue 3’s composition API provides us a 4th way to extract reusable code, which might look something like this:


Now we’re creating components using the composition API inside functions that get imported and used in our setup method, where we have any configuration needed.

The good

We’re writing less code, so it’s easier to pull a feature from your component into a function.
It builds on your existing skills since you’re already familiar with functions.
It’s more flexible than Mixins and Scoped Slots since they’re just functions.
Intellisense, autocomplete, and typings already work in your code editor.
The not so good

Requires learning a new low-level API to define composition functions.
There are now two ways to write components instead of just the standard syntax.
Hopefully, the “why” behind the composition API is now clear to you, I know it wasn’t clear to me at first. In the next lesson I’ll be diving into the new syntax for composing components.
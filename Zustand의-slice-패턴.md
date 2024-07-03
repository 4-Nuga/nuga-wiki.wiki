## 스토어와 슬라이스

### (1) 스토어(Store)

- Zustand에서는 애플리케이션의 전역 상태를 저장하고 관리하는 역할을 하는 객체나 공간을 의미한다.

### (2) 슬라이스(Slice)

- 스토어 내의 상태를 특정 기능이나 도메인 별로 나눈 작은 단위를 말한다. 사용자 정보 관리, 주문 내역 관리 등과 같이 각각의 독립적인 기능에 대한 상태 관리 로직을 슬라이스로 분리할 수 있다.

## Zustand의 슬라이스 패턴

- Zustand에서 슬라이스 패턴을 사용하는 것은 애플리케이션의 상태 관리를 더 모듈화하고 구조화하기 위한 방법
- 상태를 여러 개의 독립적인 부분으로 나누어 관리할 수 있게 해 주고, 각각의 기능 별로 상태 관리 코드를 분리하고 싶을 때 유용하다.

### (1) 적용

- 일반적인 접근 방식은 단순히 여러 개의 create 호출을 통해 각각의 스토어를 만들고, 이들 각각을 기능 별로 관리하는 것이다.
    - 보다 구조적으로 슬라이스 패턴을 적용하고 싶다면, 상태 관리 로직을 함수나 객체로 분리하고, 분리된 함수/객체를 조합해서 최종적인 스토어를 만들 수 있다.

### (2) 예시

- 예를 들어 사용자 정보(User)와 메시지 리스트(Messages) 두 가지 기능에 대한 슬라이스를 만든다고 가정했을 때,

```tsx
// userSlice.js
import create from 'zustand'

export const createUserStore = create(set => ({
  userInfo: null,
  setUserInfo: userInfo => set({ userInfo }),
}));

// messageSlice.js
import create from 'zustand'

export const createMessageStore = create(set => ({
  messages: [],
  addMessage: message => set(state => ({ messages: [...state.messages, message] })),
}));
```

- 만들어진 Slice를 하나의 큰 Store로 결합할 수 있다. 주의할 점은 직접적으로 슬라이스 결합 메커니즘을 제공하는 것은 아니고, 개발자가 이런 구조를 직접 설계해야 한다는 것이다.
- 슬라이스의 상태와 업데이터 함수들을 수동으로 결합하는 경우, 아래와 같이 선언할 수 있다.
    
    ```tsx
    // store.js
    import { createUserStore } from './userSlice'
    import { createMessageStore } from './messageSlice'
    
    const useStore = create(set => ({
      ...createUserStore(set),
      ...createMessageStore(set),
    }));
    ```
    
- 다만 수동으로 결합하는 방식은 간단한 경우에는 잘 작동하지만, 스토어가 커지고 복잡해질수록 당연히 관리가 어렵다.

## Slice 결합 방식

### (1) 커스텀 훅

- Zustand 스토어를 사용하는 커스텀 훅을 만들어서, 여러 Slice의 상태와 액션을 한 곳에서 관리/사용할 수 있게 한다.
- Zustand 스토어를 생성하고, React의 useStore 훅을 사용해서 상태에 접근하고 변경할 수 있다.

```tsx
// store.ts
import create from 'zustand';

const useStore = create(set => ({
  fishes: 0,
  addFish: () => set(state => ({ fishes: state.fishes + 1 })),
}));

export default useStore;
```

- 다음과 같은 store.ts 파일을 만들고, 이 스토어를 사용하는 컴포넌트에서 단순히 useStore를 import 해 와서 상태에 접근하거나 수정하는 액션을 호출한다.

```tsx
// FishCounter.tsx
import React from 'react';
import useStore from './store';

function FishCounter() {
  const fishes = useStore(state => state.fishes);
  const addFish = useStore(state => state.addFish);

  return (
    <div>
      <p>Fishes: {fishes}</p>
      <button onClick={addFish}>Add a Fish</button>
    </div>
  );
}

export default FishCounter;
```

### (2) Selector (상태 선택자) 사용

- Store의 일부 상태만을 선택적으로 구독할 수 있게 해서 이 기능을 활용하면 필요한 상태 부분만을 선택하여 성능 최적화, 코드 가독성 등을 높일 수 있다.
- 기본 사용법
    
    ```tsx
    const fishes = useStore(state => state.fishes)
    ```
    
    - 이 부분에서 `state ⇒ state.fishes`  가 selector 함수이다. 이 함수는 스토어의 전체 상태에서 fishes 부분만을 선택해서 반환하고, 이 반환값을 구독하게 된다.
- TypeScript를 사용하면 selector 함수에서 반환하는 값의 타입이 자동으로 추론되긴 하지만, 명시적인 타입 정의가 필요할 수도 있다.
    
    ```tsx
    interface StoreState {
      fishes: number;
      addFish: () => void;
    }
    
    const fishes: number = useStore((state: StoreState) => state.fishes);
    ```
    
- Selector를 사용하는 주된 이유 중 하나는 성능 최적화이다.
    - 스토어에서 여러 개의 상태 값을 관리하고는 있지만, 특정 컴포넌트에서는 그 중 일부만 필요한 경우, 해당 컴포넌트에서는 필요한 상태 값만을 선택적으로 구독해서 불필요한 리렌더링을 줄일 수 있다.

## Recoil Atom과의 차이점

### (1) Atom

- 상세한 상태 분할이 가능하고, 컴포넌트 단위의 구독이 가능하도록 하는데
- Slice 패턴화 Atom 사용 사이의 가장 큰 차이점은 Slice 패턴은 기능별로 상태와 로직을 함께 모듈화하여 관리한다는 것, Atom 사용은 애플리케이션의 상태를 더욱 세밀하게 분할해서 각각의 상태가 독립적으로 관리되는 방식이다.
- 따라서 Recoil의 Atom 은 상태를 필요한 만큼 세분화하여 관리할 수 있다는 점에서 유연한 상태 관리를 가능하게 하고, 컴포넌트 간에 상태를 공유하기가 쉽다는 장점이 있다.

### (2) Slice

- 상태 업데이트 시 변경된 부분만을 타겟으로 하는 최적화가 기본적으로 내장되어 있어서, 복잡한 설정 없이도 효율적인 상태 업데이트와 컴포넌트 리렌더링을 기대할 수 있다.
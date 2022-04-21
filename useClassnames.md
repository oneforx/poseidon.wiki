# useClassnames
## Description
## Example
In this example i will use tailwind which is class based

```jsx
import { useClassnames } from '@oneforx/poseidon'
const MyRedButton = () => {
   const buttonCns = useClassnames(["border-1", "border-red-400", "bg-red-500", "rounded", "text-white", "font-bold" ]);
   return (
       <button className={buttonCns}>My red button</button>
   );
}
```
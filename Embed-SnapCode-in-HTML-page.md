# Turn any HTML element into runnable Java

It's easy to turn any HTML element into a 'runnable' element just by adding a <script> tag:

```
  <pre id='code-sample-1'>
    IO.print("Hello World");
  </pre>

  <script type='module'>
      import SnapCode from './snapcode.js';
      SnapCode.addPlayButtonToElementForId('code-sample-1');
  </script>
```
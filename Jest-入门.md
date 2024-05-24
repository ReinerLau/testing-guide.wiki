# 准备测试

安装 jest
```shell
pnpm add jest -D
```

要测试的函数
```js
const englishCode = "en-US";
const spanishCode = "es-ES";

function getAboutUsLink(language) {
  switch (language.toLowerCase()) {
    case englishCode.toLowerCase():
      return "/about-us";
    case spanishCode.toLowerCase():
      return "/acerca-de";
  }
  return "";
}

module.exports = getAboutUsLink;
```

测试示例，用 *.spec.js 或 *.test.js 后缀
```js
const getAboutUsLink = require("./index");

test("Returns about-us for english language", () => {
  expect(getAboutUsLink("en-US")).toBe("/about-us");
});
```

# 运行测试

安装测试运行工具
```shell
pnpm add jest-cli -D
```

配置 package.json 脚本
```json
{
  "scripts": {
    "test": "jest"
  }
}
```

跑测试
```shell
pnpm test
```
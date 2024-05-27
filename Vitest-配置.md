在没 vitest.config 的情况下，vitest 会默认读取 vite.config 的配置进行测试

在有 vitest.config 的情况下，vitest 会优先读取 vitest.config 的配置

或者使用命令时添加 --config 参数手动指定配置文件

也可以利用 process.env.VITETEST 或 vite 配置下的 mode 字段动态配置测试环境下的配置

测试相关的配置放在 test 字段下
```ts
import { defineConfig } from 'vitest/config'

export default defineConfig({
  test: {
    // ...
  },
})
```

如果选择分开两个文件 vite.config 和 vitest.config 进行配置，为了不同环境下的配置相同，建议将 vite.config 的配置合并到 vitest.config 配置中再额外配置
```ts
import { defineConfig, mergeConfig } from 'vitest/config'
import viteConfig from './vite.config'

export default mergeConfig(viteConfig, defineConfig({
  test: {
    // ...
  }
}))
```
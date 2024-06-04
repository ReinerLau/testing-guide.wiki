# 模块导出的某部分

```ts
vi.mock("~/utils", async (importOriginal) => {
    const mod = await importOriginal<typeof import("~/utils")>();
    return {
      ...mod,
      test: vi.fn(),
    };
});
```

# 参考

- https://vitest.dev/guide/mocking.html#mock-part-of-a-module
# 封装请求

export const fetchAllVideo = async () => {
  return await $fetch("/api/video");
};

# mock 请求

```diff
it("显示弹窗后查找所有视频", async () => {
+    const mockedData = [{ id: 1, name: "test" }];
+    const fetchAllVideo = vi.hoisted(() => vi.fn());
+    vi.mock("~/utils/api/video", () => ({
+      fetchAllVideo,
+    }));
+    fetchAllVideo.mockResolvedValue(mockedData);

    const { showSidebar, videoList } = useSetup();
    await showSidebar();

    expect(videoList.value).toEqual(mockedData);
});
```

# 原理

vi.mock 默认在所有模块 import 前执行，即提升到顶部执行，所有回调执行时正常情况下无法获取当前测试作用域下的任何变量，所以使用 vi.hoisted 将回调需要的变量也提升到顶部

相当于
```ts
const fetchAllVideo = vi.fn();
vi.mock("~/utils/api/video", () => ({
   fetchAllVideo,
}));
const { fetchAllVideo } = import("~/utils/api/video")
```

# 参考

- https://vitest.dev/api/vi.html#vi-mock
- https://vitest.dev/guide/mocking.html#modules
- https://vitest.dev/api/vi.html#vi-hoisted
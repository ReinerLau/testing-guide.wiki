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

# 参考

- https://vitest.dev/api/vi.html#vi-mock
- https://vitest.dev/guide/mocking.html#modules
- https://vitest.dev/api/vi.html#vi-hoisted
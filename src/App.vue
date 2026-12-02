<script setup lang="ts">
import { computed, onBeforeUnmount, onMounted, ref } from "vue";
import WireGuardRelayConfigGenerator from "./wireguard-relay-config-generator/WireGuardRelayConfigGenerator.vue";
import GamesrvLaunchScriptGenerator from "./gamesrv-launch-script-generator/GamesrvLaunchScriptGenerator.vue";

interface ToolItem {
    name: string;
    path: string;
    description: string;
    icon: "shield" | "terminal";
    component: typeof WireGuardRelayConfigGenerator;
}

const tools: ToolItem[] = [
    {
        name: "WireGuard 中继配置",
        path: "/wireguard-relay-config-generator",
        description: "生成 WireGuard 中继节点与客户端配置",
        icon: "shield",
        component: WireGuardRelayConfigGenerator,
    },
    {
        name: "游戏服务器脚本",
        path: "/gamesrv-launch-script-generator",
        description: "生成 hm-gamesrv 游戏服务器 Podman 启动脚本",
        icon: "terminal",
        component: GamesrvLaunchScriptGenerator,
    },
];

const normalizePath = () => window.location.pathname.replace(/\/+$/, "") || "/";

const currentPath = ref(normalizePath());
const defaultTool = tools[0] as ToolItem;

const activeTool = computed<ToolItem>(() => tools.find((tool) => tool.path === currentPath.value) ?? defaultTool);

// 切换工具走客户端跳转，避免整页重载；中键、Ctrl/⌘+点击仍然交给浏览器新开标签。
const navigate = (event: MouseEvent, path: string) => {
    if (event.metaKey || event.ctrlKey || event.shiftKey || event.altKey) return;

    event.preventDefault();
    if (currentPath.value === path) return;

    history.pushState({}, "", path);
    currentPath.value = path;
};

const syncPath = () => {
    currentPath.value = normalizePath();
};

onMounted(() => {
    window.addEventListener("popstate", syncPath);
});

onBeforeUnmount(() => {
    window.removeEventListener("popstate", syncPath);
});
</script>

<template>
    <div class="flex h-screen w-screen overflow-hidden bg-slate-100 text-slate-900">
        <aside class="flex w-56 shrink-0 flex-col border-r border-slate-200 bg-[#fbfcfd]">
            <div class="flex items-center gap-2.5 px-4 pt-4 pb-3">
                <span
                    class="grid h-8 w-8 shrink-0 place-items-center rounded-[9px] bg-linear-to-br from-sky-500 to-indigo-600 text-sm font-bold text-white shadow-sm"
                >
                    H
                </span>
                <span class="flex min-w-0 flex-col leading-tight">
                    <span class="text-[13px] font-semibold text-slate-900">HM Tools</span>
                    <span class="text-[11px] text-slate-400">小工具集合</span>
                </span>
            </div>

            <nav class="flex-1 overflow-y-auto px-2 pb-2">
                <p class="px-2 pb-1.5 text-[10px] font-semibold tracking-[0.12em] text-slate-400 uppercase">工具</p>
                <a
                    v-for="tool in tools"
                    :key="tool.path"
                    :href="tool.path"
                    :title="tool.description"
                    :aria-current="activeTool.path === tool.path ? 'page' : undefined"
                    @click="navigate($event, tool.path)"
                    class="relative flex items-center gap-2.5 rounded-md px-3 py-2 text-[13px] transition-colors"
                    :class="
                        activeTool.path === tool.path
                            ? 'bg-sky-50 font-medium text-sky-950'
                            : 'text-slate-600 hover:bg-slate-100 hover:text-slate-900'
                    "
                >
                    <span
                        v-if="activeTool.path === tool.path"
                        class="absolute top-2 bottom-2 left-0 w-0.5 rounded-full bg-sky-500"
                    ></span>
                    <svg
                        v-if="tool.icon === 'shield'"
                        viewBox="0 0 20 20"
                        class="h-4 w-4 shrink-0"
                        :class="activeTool.path === tool.path ? 'text-sky-600' : 'text-slate-400'"
                        fill="none"
                        stroke="currentColor"
                        stroke-width="1.6"
                        aria-hidden="true"
                    >
                        <path
                            d="M10 2.8 16 5v5.2c0 3.3-2.4 5.9-6 7-3.6-1.1-6-3.7-6-7V5l6-2.2Z"
                            stroke-linejoin="round"
                        />
                        <path d="M7.6 9.9 9.4 11.7l3.2-3.4" stroke-linecap="round" stroke-linejoin="round" />
                    </svg>
                    <svg
                        v-else
                        viewBox="0 0 20 20"
                        class="h-4 w-4 shrink-0"
                        :class="activeTool.path === tool.path ? 'text-sky-600' : 'text-slate-400'"
                        fill="none"
                        stroke="currentColor"
                        stroke-width="1.6"
                        aria-hidden="true"
                    >
                        <rect x="3" y="4" width="14" height="12" rx="2.5" />
                        <path d="M6.5 8.2 8.7 10l-2.2 1.8M10.5 11.8h3" stroke-linecap="round" stroke-linejoin="round" />
                    </svg>
                    <span class="truncate">{{ tool.name }}</span>
                </a>
            </nav>
        </aside>

        <main class="min-w-0 flex-1 overflow-hidden bg-white">
            <component :is="activeTool.component" class="h-full w-full" />
        </main>
    </div>
</template>

<style scoped></style>

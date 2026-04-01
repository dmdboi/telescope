<script type="text/ecmascript-6">
import StylesMixin from './../../mixins/entriesStyles';

export default {
    mixins: [
        StylesMixin,
    ],

    data() {
        return {
            entry: null,
            batch: [],
            currentRequestTab: 'payload',
            currentResponseTab: 'response',
            payloadExpanded: true,
            responseExpanded: true
        };
    },

    methods: {
        togglePayload() {
            this.payloadExpanded = !this.payloadExpanded;
        },
        toggleResponse() {
            this.responseExpanded = !this.responseExpanded;
        }
    }
}
</script>

<template>
    <preview-screen title="Request Details" resource="requests" :id="$route.params.id" entry-point="true">
        <template slot="table-parameters" slot-scope="slotProps">
            <tr>
                <td class="table-fit text-muted">Method</td>
                <td>
                    <span class="badge" :class="'badge-' + requestMethodClass(slotProps.entry.content.method)">
                        {{ slotProps.entry.content.method }}
                    </span>
                </td>
            </tr>

            <tr>
                <td class="table-fit text-muted">Controller Action</td>
                <td>
                    {{ slotProps.entry.content.controller_action }}
                </td>
            </tr>

            <tr v-if="slotProps.entry.content.middleware">
                <td class="table-fit text-muted">Middleware</td>
                <td>
                    {{ slotProps.entry.content.middleware.join(', ') }}
                </td>
            </tr>

            <tr>
                <td class="table-fit text-muted">Path</td>
                <td>
                    {{ slotProps.entry.content.uri }}
                </td>
            </tr>

            <tr>
                <td class="table-fit text-muted">Status</td>
                <td>
                    <span class="badge" :class="'badge-' + requestStatusClass(slotProps.entry.content.response_status)">
                        {{ slotProps.entry.content.response_status }}
                    </span>
                </td>
            </tr>

            <tr>
                <td class="table-fit text-muted">Duration</td>
                <td>{{ slotProps.entry.content.duration || '-' }} ms</td>
            </tr>

            <tr>
                <td class="table-fit text-muted">IP Address</td>
                <td>
                    {{ slotProps.entry.content.ip_address || '-' }}
                </td>
            </tr>

            <tr>
                <td class="table-fit text-muted">Memory usage</td>
                <td>{{ slotProps.entry.content.memory || '-' }} MB</td>
            </tr>
        </template>

        <div slot="after-attributes-card" slot-scope="slotProps">
            <div class="card mt-5 overflow-hidden">
                <ul class="nav nav-pills">
                    <li class="nav-item">
                        <a
                            class="nav-link"
                            :class="{ active: currentRequestTab == 'payload' }"
                            href="#"
                            v-on:click.prevent="currentRequestTab = 'payload'"
                            >Payload</a
                        >
                    </li>
                    <li class="nav-item">
                        <a
                            class="nav-link"
                            :class="{ active: currentRequestTab == 'headers' }"
                            href="#"
                            v-on:click.prevent="currentRequestTab = 'headers'"
                            >Headers</a
                        >
                    </li>
                    <li class="nav-item ml-auto">
                        <a
                            class="nav-link"
                            href="#"
                            v-on:click.prevent="togglePayload"
                            title="Toggle Payload"
                        >
                            <svg v-if="payloadExpanded" xmlns="http://www.w3.org/2000/svg" viewBox="0 0 20 20" style="width: 16px; height: 16px; display: inline-block; vertical-align: middle;">
                                <path fill="currentColor" fill-rule="evenodd" d="M4 10a.75.75 0 01.75-.75h10.5a.75.75 0 010 1.5H4.75A.75.75 0 014 10z" clip-rule="evenodd" />
                            </svg>
                            <svg v-else xmlns="http://www.w3.org/2000/svg" viewBox="0 0 20 20" style="width: 16px; height: 16px; display: inline-block; vertical-align: middle;">
                                <path fill="currentColor" fill-rule="evenodd" d="M10 4a.75.75 0 01.75.75v4.5h4.5a.75.75 0 010 1.5h-4.5v4.5a.75.75 0 01-1.5 0v-4.5h-4.5a.75.75 0 010-1.5h4.5v-4.5A.75.75 0 0110 4z" clip-rule="evenodd" />
                            </svg>
                        </a>
                    </li>
                </ul>
                <div v-show="payloadExpanded" class="code-bg p-4 mb-0 text-white collapse-content">
                    <copy-clipboard :data="slotProps.entry.content[currentRequestTab]">
                        <vue-json-pretty :data="slotProps.entry.content[currentRequestTab]"></vue-json-pretty>
                    </copy-clipboard>
                </div>
            </div>
            <div class="card mt-5">
                <ul class="nav nav-pills">
                    <li class="nav-item">
                        <a
                            class="nav-link"
                            :class="{
                                active: currentResponseTab == 'response',
                            }"
                            href="#"
                            v-on:click.prevent="currentResponseTab = 'response'"
                            >Response</a
                        >
                    </li>
                    <li class="nav-item">
                        <a
                            class="nav-link"
                            :class="{
                                active: currentResponseTab == 'response_headers',
                            }"
                            href="#"
                            v-on:click.prevent="currentResponseTab = 'response_headers'"
                            >Headers</a
                        >
                    </li>
                    <li class="nav-item">
                        <a
                            class="nav-link"
                            :class="{ active: currentResponseTab == 'session' }"
                            href="#"
                            v-on:click.prevent="currentResponseTab = 'session'"
                            >Session</a
                        >
                    </li>
                    <li class="nav-item ml-auto">
                        <a
                            class="nav-link"
                            href="#"
                            v-on:click.prevent="toggleResponse"
                            title="Toggle Response"
                        >
                            <svg v-if="responseExpanded" xmlns="http://www.w3.org/2000/svg" viewBox="0 0 20 20" style="width: 16px; height: 16px; display: inline-block; vertical-align: middle;">
                                <path fill="currentColor" fill-rule="evenodd" d="M4 10a.75.75 0 01.75-.75h10.5a.75.75 0 010 1.5H4.75A.75.75 0 014 10z" clip-rule="evenodd" />
                            </svg>
                            <svg v-else xmlns="http://www.w3.org/2000/svg" viewBox="0 0 20 20" style="width: 16px; height: 16px; display: inline-block; vertical-align: middle;">
                                <path fill="currentColor" fill-rule="evenodd" d="M10 4a.75.75 0 01.75.75v4.5h4.5a.75.75 0 010 1.5h-4.5v4.5a.75.75 0 01-1.5 0v-4.5h-4.5a.75.75 0 010-1.5h4.5v-4.5A.75.75 0 0110 4z" clip-rule="evenodd" />
                            </svg>
                        </a>
                    </li>
                </ul>
                <div v-show="responseExpanded" class="code-bg p-4 mb-0 text-white collapse-content">
                    <copy-clipboard :data="slotProps.entry.content[currentResponseTab]">
                        <vue-json-pretty :data="slotProps.entry.content[currentResponseTab]"></vue-json-pretty>
                    </copy-clipboard>
                </div>
            </div>

            <!-- Additional Information -->
            <related-entries :entry="entry" :batch="batch"> </related-entries>
        </div>
    </preview-screen>
</template>

<style scoped>
.collapse-content {
    transition: all 0.3s ease-in-out;
}

.nav-link svg {
    opacity: 0.7;
    transition: opacity 0.2s;
}

.nav-link:hover svg {
    opacity: 1;
}
</style>

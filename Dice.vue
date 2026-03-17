<script setup>
import {ref} from 'vue';

const counts = ref({
    1: 0,
    2: 0,
    3: 0,
    4: 0,
    5: 0,
    6: 0,
});

const rolls = ref([null]);

const rollDice = () => {
    const newCounts = {1: 0, 2: 0, 3: 0, 4: 0, 5: 0, 6: 0};
    rolls.value = [];

    for (let i = 0; i < 8; i++) {
        const roll = Math.ceil(Math.random() * 6);
        rolls.value.push(roll);
        newCounts[roll]++;
    }

    counts.value = newCounts;
};
</script>

<template>
    <button @click="rollDice">Gooi!</button>

    <p>Rolls: {{ rolls.join(', ') }}</p>

    <table>
        <thead>
            <tr>
                <th>Getal</th>
                <th>Aantal</th>
            </tr>
        </thead>

        <tbody>
            <tr v-for="i in 6" :key="i">
                <td>{{ i }}</td>
                <td>{{ counts[i] }}</td>
            </tr>
        </tbody>
    </table>
</template>

<style></style>

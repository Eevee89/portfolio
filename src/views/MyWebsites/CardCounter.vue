<template>
    <ion-page>
        <ion-content class="ion-padding">
        
        <div class="project-header">
            <h1>Compteur de points</h1>
            <ion-badge color="warning">En cours</ion-badge>
            <p class="ion-text-uppercase">Projet perso - 2026/2027</p>
        </div>

        <div class="main-preview">
            <ion-row class="ion-justify-content-around">
                <img alt="CardCounter" src="@/resources/cardcounter_round.png" />
                <img alt="CardCounter" src="@/resources/cardcounter_settings.png" />
                <img alt="CardCounter" src="@/resources/cardcounter_stats.png" />
            </ion-row>
        </div>

        <ion-row class="ion-margin-top">
            <ion-chip outline color="primary">
                <ion-avatar style="--size: 24px;">
                    <img class="logo" alt="Ionic" src="@/resources/ionic.png"></img>
                </ion-avatar>
                <ion-label>Ionic</ion-label>
            </ion-chip>
            <ion-chip outline color="secondary">
                <ion-avatar style="--size: 24px;">
                    <img class="logo" alt="JQuery" src="@/resources/vuejs.png"></img>
                </ion-avatar>
                <ion-label>VueJS</ion-label>
            </ion-chip>
            <ion-chip outline color="tertiary">
                <ion-avatar style="--size: 24px;">
                    <img class="logo" alt="JQuery" src="@/resources/pinia.png"></img>
                </ion-avatar>
                <ion-label>Pinia</ion-label>
            </ion-chip>
        </ion-row>

        <ion-list lines="none" class="ion-margin-top">
            <ion-item-group>
                <ion-item-divider color="primary">
                    <ion-label>Le projet</ion-label>
                </ion-item-divider>
                <ion-item>
                    <p>
                        Ce projet propose plusieurs types de compteurs pour permettre de compter les points aux cartes, ou autres jeux.
                        <br>
                        - 2 compteurs dit "classiques" : un à incrément, un autre à saisie libre.
                        <br>
                        - des compteurs plus spécifiques, notamment tarot pour l'instant.

                        <br><br>
                        Une page de stats recense les différentes manches et les scores des joueurs.
                    </p>
                </ion-item>
            </ion-item-group>

            <ion-item-group class="ion-margin-top">
                <ion-item-divider color="primary">
                    <ion-label>Challenges & Apprentissages</ion-label>
                </ion-item-divider>
                <ion-item>
                    <ul>
                    <li>Gestion des joueurs et des parties via des <strong>stores</strong> avec Pinia.</li>
                    <li>Persistance des parties dans une base de données locale via <strong>IDB (IndexedDB)</strong></li>
                    </ul>
                </ion-item>
            </ion-item-group>
        </ion-list>

        <ion-row class="ion-margin-top ion-justify-content-center">
            <ion-button fill="outline" href="https://card-counter.jorismartin.fr" target="_blank">
                <ion-icon slot="start" :icon="globeOutline"></ion-icon>
                Tester
            </ion-button>
        </ion-row>

        </ion-content>
    </ion-page>
</template>

<script setup>
import { globeOutline } from 'ionicons/icons';
import { 
    IonPage,
    IonContent,
    IonRow, 
    IonBadge,
    IonChip,
    IonLabel,
    IonIcon,
    IonAvatar,
    IonList, 
    IonItem,
    IonItemDivider,
    IonItemGroup,
    IonButton 
} from '@ionic/vue';
</script>

<style scoped>
.project-header h1 {
    font-size: 2rem;
    font-weight: bold;
    margin-bottom: 5px;
}

.main-preview ion-row {
    width: 100%;
}

.main-preview img {
    border-radius: 15px;
    box-shadow: 0 4px 12px rgba(0,0,0,0.1);
    width: 25%;
}

ul {
    padding-inline-start: 20px;
    font-size: 0.9rem;
    color: var(--ion-color-step-600);
}

.tech-stack {
    display: flex;
    flex-wrap: wrap;
    gap: 5px;
}
</style>

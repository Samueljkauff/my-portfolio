<template>
  <div class="w-full flex flex-col p-1 bg-[#000c1d] items-center">
    <h1 v-if="section == 'code'" class="text-6xl text-[#ffd60a] text-center pb-12 pt-12 font-bold!">
      My Code Projects
    </h1>
    <h1 v-if="section == 'research'" class="text-6xl text-[#ffd60a] text-center pb-12 pt-12 font-bold!">
      My Research
    </h1>
    <h1 v-if="section == 'design'" class="text-6xl text-[#ffd60a] text-center pb-12 pt-12 font-bold!">
      My Design Projects
    </h1>
    <div class="grid grid-cols-1 md:grid-cols-2 gap-12 w-full max-w-7xl pb-12 px-6">
    <a
      v-for="project in projectList.filter(p => p.type === section)"
      :key="project.title"
      :href="project.link"
      target="_blank"
      rel="noopener noreferrer"
      :class="project.type === 'research' ? 'md:col-span-2' : ''">
      <ProjectCard :project="project"
      />
    </a>
    </div>
  </div>
</template>

<script lang="ts">
import ProjectCard from './ProjectCard.vue';
import structrsImg from '@/images/Structrs.png';
import dailyAlbumImg from '@/images/Daily-Album.png';
import journalImg from '@/images/Journal.png';
import jwtFlowImg from '@/images/JwtFlow.png';
import impsPizzaImg from '@/images/Imps.png';
import TrackUImg from '@/images/TrackU.png';
import type { Projects } from '@/interfaces/projects';
import LMSImage from '@/images/Learning Management System.png'


export default {
  data () {
    return {
      projectList: [{
        title: 'Structrs',
        image: structrsImg,
        description: 'Organize your files easily with Structrs. Structrs is an agentic file organizer that determines where a newly downloaded file belongs and moves it in real time.',
        link: 'https://github.com/Samueljkauff/Structrs',
        type: 'code'
      },
      {
        title: 'Daily Album',
        image: dailyAlbumImg,
        description: 'A mobile app that provides a daily album recommendation based off your Spotify statistics.',
        link: 'https://github.com/Samueljkauff/daily-album',
        type: 'code'
      },
      {
        title: 'Journal To Do List',
        image: journalImg,
        description: 'Manage your past present and future using Journal To Do List.',
        link: 'https://github.com/Samueljkauff/Journal-and-To-Do-List',
        type: 'code'
      },
      {
        title: 'Track U (In Progress)',
        image: TrackUImg,
        description: 'A dashboard to display your raw data from Spotify.',
        link: 'https://github.com/Samueljkauff/Track-U',
        type: 'code'
      },
      {
        title: 'Learning Management System',
        image: LMSImage,
        description: 'A web application that allows users to learn subjects. Register as a student or teacher and start learning now! Teachers are able to create courses and assess students while students can enroll in courses and learn material. DISCLAIMER: This was a collaborative web app project done in a team of six for a Revature training course. MY RESPONSIBLITIES: Login and register flow and frontend forms. full JWT flow and lifecycle. This app was created initially in a monolithic architecture and later was converted to a micro service architecture',
        link: 'https://github.com/Samueljkauff/Learning-Management-System',
        type: 'code',
      },
      {
        title: 'JWT Auth Flow',
        image: jwtFlowImg,
        description: 'An infograph designed and created by me using infogram.com. This infogram explains a classic, simplified JWT flow.',
        link: 'https://infogram.com/jwt-login-poster-1h9j6q75ked5v4g',
        type: 'design',
      },
      {
        title: "Impellizzeri's Pizza Hero Section",
        image: impsPizzaImg,
        description: "Concept hero section for Impellizzeri's Pizza in Louisville Kentucky. This is an unofficial design created for design practice only.",
        link: 'https://impellizzeris.com/',
        type: 'design',
      },
      {
          title: "Published Research Paper — IEEE",
          image: '',
          description: "Intelligent eyes in the sky are redefining how smart cities see the world. The rapid expansion of smart city initiatives has driven the need for efficient and real-time vehicle monitoring solutions. Traditional surveillance systems, dependent on static cameras and cloud-based computation, face limitations in scalability, energy efficiency, and responsiveness. This study explores the performance of a lightweight deep learning model, YOLOv11n, for drone-based car recognition aimed at enhancing campus and urban safety. The system was designed to identify commonly used vehicle types often associated with theft or unauthorized parking incidents, leveraging a small yet diverse set of aerial and web-sourced images. The YOLOv11n classifier achieved a top-1 accuracy of 95.95% and a top-5 accuracy of 100%, demonstrating strong generalization even under limiteddata conditions. The results highlight YOLOv11's suitability for real-time, edge-based deployment in intelligent surveillance and smart parking applications. Future work will focus on model optimization, broader dataset expansion, and embedded testing on UAV hardware for autonomous security operations.",
          link: 'https://ieeexplore.ieee.org/abstract/document/11467943',
          type: 'research',
        }] as Projects[]
    }
  },
  props: {
    section: {
      type: String,
      required: true,
    }
  },
  components: {
    ProjectCard
  }
};
</script>

<style>
.project {
  background-color: #001d3d;
  color: #d8f3dc;
  padding: 20px;
  border-radius: 10px;
  text-align: center;
  font-size: 20px;
  transition: transform 0.2s ease;
}

.project:hover {
  transform: scale(1.05);
}
</style>

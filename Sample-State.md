```javascript

{
  entities: {
    projects: {
      1: {
        id: 1,
        name: "Develop Banana Backend",
        description: "Set up backend with Rails",
        creatorId: 1,
        teamId: 1
      },

      2: {
        id: 2,
        name: "Develop Banana Frontend",
        description: "Set up frontend with React",
        creatorId: 2,
        teamId: 2
      }
    },

    tasks: {
      1: {
        id: 1,
        name: "Create Database Tables",
        description: "Create tables for unique entities",
        dueDate: null,
        priority: null,
        done: false,
        creatorId: 1,
        projectId: 1,
        sectionID: 1
      },

      2: {
        id: 2,
        name: "Seed Database Tables",
        description: "Seed tables for unique entities",
        dueDate: null,
        priority: null,
        done: false,
        creatorId: 1,
        projectId: 1,
        sectionID: null
      }
    },

    teams: {
      1: {
        id: 1,
        name: "Backend Team",
        description: "",
        creatorId: 1
      },

      2: {
        id: 2,
        name: "Frontend Team",
        description: "",
        creatorId: 2
      }
    },

    users: {
      1: {
        id: 1,
        username: "ali-backend",
        email: "ali-backend@sampleEmail.com",
        role: "backend-developer",
        pronouns: "",
        aboutMe: ""
      },

      2: {
        id: 2,
        username: "ali-frontend",
        email: "ali-frontend@sampleEmail.com",
        role: "frontend-developer",
        pronouns: "",
        aboutMe: ""
      }
    },

    sections: {
      1: {
        id: 1,
        name: "Todo",
        projectId: 1
      }
    },

    usersTasks: {
      1: {
        id: 1,
        userId: 1,
        taskId: 1
      },

      2: {
        id: 2,
        userId: 1,
        taskId: 2
      }
    },

    usersProjects: {
      1: {
        id: 1,
        userId: 1,
        projectId: 1
      },

      2: {
        id: 2,
        userId: 2,
        projectId: 2
      }
    },

    usersTeams: {
      1: {
        id: 1,
        userId: 1,
        teamId: 1
      },

      2: {
        id: 2,
        userId: 2,
        teamId: 2
      }
    }
  },

  session: {
    currentUserId: 1
  },

  ui: {
    loading: true
  },

  errors: {
    signUp: ["Username already taken", "Password must be at least 6 characters"],
    signIn: ["Incorrect username/password combination"],
    teamForm: ["Team must have a name"],
    projectForm: ["Project must have a name"],
    taskForm: ["Project must have a name"]
  }
}

```
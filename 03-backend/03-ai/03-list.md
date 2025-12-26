# AI Structure

## 1. List of services

|         Title         |  Section   |                                WorkFlow Status                                 |                                       Description                                       |
|:---------------------:|:----------:|:------------------------------------------------------------------------------:|:---------------------------------------------------------------------------------------:|
|     Basic AI Core     |  AI-Core   | Each service can use as one node on workflow or call direct as single function |                                                                                         |
|   Capture Documents   |  AI-Core   | This service can use as one node on workflow or call direct as single function | Upload / Capture / Chunk / Store (Qdront /Postgresql) / List on both of admin and front |
|   Framework Mapping   |  GRC Core  |                                       -                                        |     Map Compliance / Audit / Maturity finished plan from framework 1 to framework 2     |
|        ChatBot        |  AI-Core   |        Socket base chatbot, at this time no any plan to use in workflow        |                      Base of system and Company trusted documents                       |
|   AI help on tasks    | All Tasks  |   workflow (Just run as single workflow by multi nodes, AI and Core service)   |            Help people to find better way to do the task base of task source            |
| AI verification tasks | All Tasks  |   workflow (Just run as single workflow by multi nodes, AI and Core service)   |    Help managers to check task activity base on user uploaded documents and actions     |
|     AI Compliance     | Compliance |   workflow (Just run as single workflow by multi nodes, AI and Core service)   |                   Update control data (as task) by uploaded documents                   |
|       AI Audit        |   Audit    |   workflow (Just run as single workflow by multi nodes, AI and Core service)   |                   Update control data (as task) by uploaded documents                   |
|      AI Maturity      |  Maturity  |   workflow (Just run as single workflow by multi nodes, AI and Core service)   |                   Update control data (as task) by uploaded documents                   |
|     AI Governance     | Governance |           workflow or call direct on front (Should talk about this)            |                    Organizational chart and Roles and Responsibility                    |
|        AI Risk        |    Risk    |                                       -                                        |                                            -                                            |
|     Policy Center     |  GRC Core  |                                       -                                        |         Create a needed control (Framework and Domain) data for a system by AI          |

## 2. History
AI service has two versions, At this time we use version one in a GRC platform, this version works fine in AI Compliance, AI help on tasks And Chatbot, but some improvement needed and now we focus on development version two.

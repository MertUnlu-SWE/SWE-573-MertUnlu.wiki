# Requirements of Mysterium Project

## Project Overview
The project Mysterium involves creating a platform where users can share, research, and discuss mysterious objects with unknown functions. Users can upload images and descriptions of the objects, tag them with semantic attributes, and interact with others through comments, upvotes, and downvotes. The platform emphasizes the integration of Wikidata for enhanced tagging and categorization, enabling a semantic search experience.

---

## Functional Requirements

### User Management

- 1.1. Users can register and log in to Mysterium.
- 1.2. User profiles will include bio, posts, comments.
- 1.3. Admins can delete user accounts. However, posts with comments will remain on the platform.
- 1.4. Users cannot post anonymously.
- 1.5. Moderators have privileges to manage user-generated content and user accounts.
- 1.6. Users can delete their accounts.

### Content Creation and Management

2.1. **Post Creation:** Users can create posts on Mysterium, describing an object using various attributes such as:
   - 2.1.1. Optional fields such as material, size, color, weight, shape, texture, volume, taste, condition, and markings etc.
   - 2.1.2. Adding semantic tags connected to Wikidata entities and uploading images.

2.2. **Comments and Interaction:**
   - 2.2.1. Users can comment on posts, ask questions, or share insights.
   - 2.2.2. Users can upvote-downvote comments.
   - 2.2.3. Users can bookmark their own comments.

2.3. **Tagging and Semantic Search:**
   - 2.3.1. Users can add multiple semantic tags, linking them to relevant Wikidata entries.
   - 2.3.2. Advanced search functionality to filter posts by attributes and tags.

2.4. **Resolution System:**
   - 2.4.1. Posts can be marked as "solved" when an object's function or identity is agreed upon.
   - 2.4.2. Solved status can be updated by the post creator or moderators.
   - 2.4.3. There cen be only one "solved" comment per post.

### Content Visibility and Interaction

- 3.1. A feed page showing the latest or trending posts on Mysterium.
- 3.2. Advanced filtering options for posts based on object attributes, title, sorting or semantic tags.
- 3.3. Users can upvote or downvote posts and comments to indicate their relevance or helpfulness.

### Moderation and Administration

- 4.1. Moderators have privileges to manage content.
- 4.2. Moderators have privileges to resolve disputes, and oversee the tagging system.
---

## Non-Functional Requirements

### Technology Stack

5.1. **Backend:** Python Django.
5.2. **Database:** PostgreSQL, hosted on AWS RDS.
5.3. **Frontend:** Bootstrap CSS for design and responsiveness and Glider JS for main page design.
5.4. **Deployment:** Render is used for deployment of built docker image.
5.5. The platform supports computational operations, such as semantic search and advanced filtering.

### User Privacy and Data Management

6.1. Users can choose to remain anonymous, but have to login for specific actions(upvote-downvote, comment, create post, bookmark comment, mark as solved).
6.2. User data such as posts with comments, will persist even after account deletion.

### Performance and Scalability

7.1. The platform supports efficient search capabilities and semantic filtering.
7.2. The architecture ensures smooth interactions, even for long discussions or large datasets.

### Usability and Accessibility

8.1. The user interface is intuitive and optimized for both desktop and mobile devices.
8.2. The platform avoids a generic forum structure, focusing specifically on mysterious objects and their exploration.

---

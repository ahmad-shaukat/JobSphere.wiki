# MVP

JobSphere, is a web application designed to simplify the process of managing interviews and projects. It aims to offer a centralize hub where members can stay updated on ongoing interviews and projects while providing user friendly UI.

## 1. Creation of New Account, log in, log out, and guest/demo login 

- Users can sign up, login, and logout.
- Users can navigate the site using demo account.
- Users can use certain features without logging in (eg. interviews, favorite job list, community page, jobs and dashboard)
- Logged in users are directed to dashboard, they can create interviews, create favorite list, search and add available jobs to the favorite list.
- Logged out users are directed to homepage. 

## 3. Profile/Dashboard

- Read: Users can view profile information.
- Update: Users can update the profile information (eg. Hometown, Name, Email)
- Edit: Logged in users can edit the dashboard, user can change graph showing data for interviews or projects. 

## 2. Interviews

- Create: Logged in users can create interviews, using type, position and location.
- Read: Logged in users can see all of the interviews, including the ones pending, scheduled and declined. 
- Update: Logged in users can update the status of the interviews.
- Delete: Logged in users can delete the interviews.

## 3. Favorite List
- Create: Logged in users can create favorite list.
- Read: Logged in users can view all the favorite list. 
- Update: Logged in users can update the list.
- Delete: Logged in users can delete the list. 

## 4. Adding jobs to the favorite list
- user can add jobs to the favorite list. 
- user can remove jobs from the favorite list. 

## 4. Discussion / Users interactions
- Logged in users can see other users upcoming and declined interviews on community page.  
- Logged in users can comment on upcoming and declined interviews of the other users. 
    - Create: Logged in users can create comment under pending, scheduled or declined interview.   
    - Read: Logged in users can see all the comments on a specific upcoming or decline interview. 
    - Update: Logged in user can update the comment. 
    - Delete: Logged in users can delete their comment.

## 5. Jobs Api 
- Logged in user can search/View jobs near hometown
- Each job shows description, company name, and position type. 

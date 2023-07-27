# Frontend
📦src<br></br>
 ┣ 📂api<br></br>
 ┃ ┗ 📜axiosHandler.ts<br></br>
 ┣ 📂app<br></br>
 ┃ ┣ 📂(membership)<br></br>
 ┃ ┃ ┣ 📂login<br></br>
 ┃ ┃ ┃ ┣ 📜page.styled.ts<br></br>
 ┃ ┃ ┃ ┗ 📜page.tsx<br></br>
 ┃ ┃ ┗ 📂mypage<br></br>
 ┃ ┃ ┃ ┗ 📂[memberId]<br></br>
 ┃ ┃ ┃ ┃ ┣ 📜page.styled.ts<br></br>
 ┃ ┃ ┃ ┃ ┗ 📜page.tsx<br></br>
 ┃ ┣ 📂movies
 ┃ ┃ ┗ 📂[movieId]
 ┃ ┃ ┃ ┣ 📜page.styled.ts
 ┃ ┃ ┃ ┗ 📜page.tsx
 ┃ ┣ 📂questions
 ┃ ┃ ┣ 📂[questionId]
 ┃ ┃ ┃ ┣ 📜page.styled.ts
 ┃ ┃ ┃ ┗ 📜page.tsx
 ┃ ┃ ┣ 📂create
 ┃ ┃ ┃ ┣ 📜page.styled.ts
 ┃ ┃ ┃ ┗ 📜page.tsx
 ┃ ┃ ┣ 📂edit
 ┃ ┃ ┃ ┗ 📂[questionId]
 ┃ ┃ ┃ ┃ ┣ 📜page.styled.ts
 ┃ ┃ ┃ ┃ ┗ 📜page.tsx
 ┃ ┃ ┣ 📜page.styled.ts
 ┃ ┃ ┗ 📜page.tsx
 ┃ ┣ 📂search
 ┃ ┃ ┣ 📜page.styled.ts
 ┃ ┃ ┗ 📜page.tsx
 ┃ ┣ 📜_document.js
 ┃ ┣ 📜favicon.ico
 ┃ ┣ 📜layout.tsx
 ┃ ┣ 📜page.styled.ts
 ┃ ┗ 📜page.tsx
 ┣ 📂assets
 ┃ ┣ 📜GoogleLogo.svg
 ┃ ┣ 📜LoginLogo.svg
 ┃ ┣ 📜StarHalfLeft.svg
 ┃ ┣ 📜StarHalfRight.svg
 ┃ ┣ 📜close.svg
 ┃ ┣ 📜emptyStar.svg
 ┃ ┣ 📜faStarHalf.svg
 ┃ ┣ 📜fullStar.svg
 ┃ ┣ 📜halfStar.svg
 ┃ ┣ 📜heart.svg
 ┃ ┣ 📜moovdaLogo.svg
 ┃ ┣ 📜penIcon.svg
 ┃ ┣ 📜plus.svg
 ┃ ┗ 📜questionsvg.svg
 ┣ 📂components
 ┃ ┣ 📂CommentBox
 ┃ ┃ ┣ 📜Comment.styled.ts
 ┃ ┃ ┗ 📜Comment.tsx
 ┃ ┣ 📂CommentModal
 ┃ ┃ ┣ 📜Modal.styled.ts
 ┃ ┃ ┗ 📜Modal.tsx
 ┃ ┣ 📂Filter
 ┃ ┃ ┣ 📜NavigationBar.styled.ts
 ┃ ┃ ┣ 📜NavigationBar.tsx
 ┃ ┃ ┣ 📜Pagination.styled.ts
 ┃ ┃ ┗ 📜Pagination.tsx
 ┃ ┣ 📂Footer
 ┃ ┃ ┣ 📜Footer.styled.ts
 ┃ ┃ ┗ 📜Footer.tsx
 ┃ ┣ 📂Header
 ┃ ┃ ┣ 📜Header.styled.ts
 ┃ ┃ ┗ 📜Header.tsx
 ┃ ┣ 📂MainCarousel
 ┃ ┃ ┣ 📜MainCarousel.tsx
 ┃ ┃ ┣ 📜slick-theme.css
 ┃ ┃ ┗ 📜slick.css
 ┃ ┣ 📂MainPoster
 ┃ ┃ ┣ 📜MainPoster.styled.ts
 ┃ ┃ ┣ 📜MainPoster.tsx
 ┃ ┃ ┗ 📜theme.ts
 ┃ ┣ 📂MyCarousel
 ┃ ┃ ┣ 📜MyCarousel.styled.ts
 ┃ ┃ ┗ 📜MyCarousel.tsx
 ┃ ┣ 📂Question
 ┃ ┃ ┣ 📜AnswerBox.styled.ts
 ┃ ┃ ┣ 📜AnswerBox.tsx
 ┃ ┃ ┣ 📜Modal.styled.ts
 ┃ ┃ ┣ 📜Modal.tsx
 ┃ ┃ ┣ 📜QuestionBox.styled.ts
 ┃ ┃ ┣ 📜QuestionBox.tsx
 ┃ ┃ ┣ 📜SearchBox.styled.ts
 ┃ ┃ ┣ 📜SearchBox.tsx
 ┃ ┃ ┗ 📜Webeditor.tsx
 ┃ ┣ 📂StaffBox
 ┃ ┃ ┣ 📜StaffBox.styled.ts
 ┃ ┃ ┗ 📜StaffBox.tsx
 ┃ ┗ 📂Starrate
 ┃ ┃ ┣ 📜StarrateShow.styled.ts
 ┃ ┃ ┗ 📜StarrateShow.tsx
 ┣ 📂lib
 ┃ ┗ 📜registry.tsx
 ┣ 📂redux
 ┃ ┣ 📂features
 ┃ ┃ ┣ 📜answerListSlice.ts
 ┃ ┃ ┣ 📜authSlice.ts
 ┃ ┃ ┣ 📜commentSlice.ts
 ┃ ┃ ┣ 📜deleteSlice.ts
 ┃ ┃ ┣ 📜dragSlice.ts
 ┃ ┃ ┣ 📜loginSlice.ts
 ┃ ┃ ┣ 📜questionIdSlice.ts
 ┃ ┃ ┣ 📜starSlice.ts
 ┃ ┃ ┗ 📜userinfoSlice.ts
 ┃ ┣ 📜provider.tsx
 ┃ ┗ 📜store.ts
 ┗ 📂styles
 ┃ ┣ 📜Globalstyle.tsx
 ┃ ┗ 📜style.tsx

# Backend



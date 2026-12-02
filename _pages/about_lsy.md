
<style>
  /* 부모 <ul>에 flexbox 적용 */
  ul {
    display: flex;
    list-style-type: none; /* 기본 점 제거 */
    padding: 0; /* 기본 여백 제거 */
    margin: 0;
    gap: 20px; /* 항목 사이 간격 */
  }

  li {
    flex: 1; /* 각 li 요소를 동일 비율로 확장 */
    max-width: 300px; /* li 요소의 최대 너비 고정 */
    word-wrap: break-word; /* 긴 단어 줄바꿈 */
    overflow-wrap: break-word; /* 추가적인 줄바꿈 지원 */
  }

  li:first-child {
    flex: 1; /* Research Interests는 기본 크기 */
    max-width: 200px; /* 최대 너비 제한 */
  }

  li:last-child {
    flex: 2; /* Publications 칸을 더 크게 */
    max-width: 600px; /* 최대 너비 제한 */
  }

  .spn5 {
    display: block; /* 텍스트를 한 줄로 */
    margin-bottom: 10px;
    color: hsl(266, 91%, 37%);
    font-size: 1rem;
  }

  .my-enumerate {
    margin: 0; /* 기본 여백 제거 */
    padding: 5px 0; /* 약간의 패딩 */
    word-wrap: break-word; /* 긴 단어 줄바꿈 */
    overflow-wrap: break-word; /* 추가적인 줄바꿈 지원 */
    white-space: normal; /* 기본 줄바꿈 동작 활성화 */
    font-size: 0.8rem;
  }

  .nested {
    padding-left: 15px; /* 중첩된 목록은 들여쓰기 */
  }
</style>



<span class="spn3">Seyoung Lee</span>

<ul>
  <li>
    <span class="spn5">Research Interests</span>
    <p class="my-enumerate">
    <i class="fa-solid fa-hashtag" style="font-size:0.7rem"></i> Software Development
    </p>
    <p class="my-enumerate">
    <i class="fa-solid fa-hashtag" style="font-size:0.7rem"></i> Data Engineering
    </p>
    <p class="my-enumerate">
    <i class="fa-solid fa-hashtag" style="font-size:0.7rem"></i> Penalization Method
    </p>
  </li>
  <li>
    <span class="spn5">Publications</span>
    <p class="my-enumerate">
      - spheresmooth: an R package for penalized piecewise geodesic curve fitting on a sphere (published)
    </p>
    <p class="my-enumerate">
    - FastKRR: Kernel Ridge Regression using 'RcppArmadillo' [Software] (published)
    </p>
    <p class="my-enumerate">
    - FastKRR: an R package for efficient kernel ridge regression with RcppArmadillo (under review)
    </p>
    <p class="my-enumerate">
      - spheresmooth (Python): Geometry-aware Spline Smoothing and Geodesic Modeling for Spherical Data in Python [Software] (published)
    </p>
    <p class="my-enumerate">
    - spheresmooth: Piecewise Geodesic Smoothing for Spherical Data [Software] (published)
    </p>
    <p class="my-enumerate">
    - Adaptive smoothing of spherical trajectories via penalized piecewise geodesic curves: a Python software (published)
    </p>
  </li>
</ul>



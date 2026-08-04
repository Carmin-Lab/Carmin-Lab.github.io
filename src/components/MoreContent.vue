<template>
  <section class="more-content">
    <header class="profile-heading">
      <p class="eyebrow">ABOUT · RESEARCH</p>
      <div class="name-row">
        <h2>庞俊杰</h2>
        <span>博士在读</span>
      </div>
      <p class="affiliation">中国科学院大学人工智能学院</p>
    </header>

    <div class="roles" aria-label="当前角色">
      <article>
        <span class="role-index">01</span>
        <div>
          <strong>CardioMind AI</strong>
          <p>发起人</p>
        </div>
      </article>
      <article>
        <span class="role-index">02</span>
        <div>
          <strong>山甲实验室</strong>
          <p>技术负责人</p>
        </div>
      </article>
    </div>

    <div class="research">
      <div class="section-title">
        <span />
        <h3>研究方向</h3>
      </div>
      <ul>
        <li>医学多模态模型的构建与基础大模型开发</li>
        <li>时空病理多模态基模构建</li>
      </ul>
    </div>

    <footer class="profile-footer">
      <span>Medical Multimodal Intelligence</span>
      <a href="https://github.com/Carmin-Lab" target="_blank" rel="noopener noreferrer">
        GitHub ↗
      </a>
    </footer>
  </section>
</template>

<style lang="scss" scoped>
.more-content {
  display: flex;
  flex-direction: column;
  margin-bottom: 12px;
  padding: 24px;
  width: 100%;
  border: 1px solid rgba(255, 224, 196, 0.13);
  border-radius: 14px;
  background:
    linear-gradient(145deg, rgba(255, 223, 190, 0.1), rgba(255, 255, 255, 0.025) 52%),
    rgba(21, 16, 24, 0.22);
  box-shadow: inset 0 1px 0 rgba(255, 255, 255, 0.06);

  .profile-heading {
    .eyebrow {
      margin-bottom: 10px;
      color: rgba(255, 217, 183, 0.64);
      font-size: 0.72rem;
      letter-spacing: 0.18em;
    }

    .name-row {
      display: flex;
      align-items: center;
      gap: 12px;

      h2 {
        font-size: 1.8rem;
        font-weight: 650;
        letter-spacing: 0.08em;
      }

      span {
        padding: 4px 10px;
        border: 1px solid rgba(255, 224, 196, 0.16);
        border-radius: 999px;
        background: rgba(255, 232, 211, 0.08);
        color: rgba(255, 241, 228, 0.82);
        font-size: 0.75rem;
      }
    }

    .affiliation {
      margin-top: 8px;
      color: rgba(255, 255, 255, 0.7);
      font-size: 0.9rem;
    }
  }

  .roles {
    display: grid;
    grid-template-columns: repeat(2, minmax(0, 1fr));
    gap: 10px;
    margin-top: 20px;

    article {
      display: flex;
      align-items: center;
      gap: 12px;
      padding: 13px 14px;
      border-radius: 10px;
      background: rgba(255, 255, 255, 0.055);

      .role-index {
        color: rgba(255, 205, 163, 0.56);
        font-family: "UnidreamLED";
        font-size: 1.05rem;
      }

      strong {
        font-size: 0.88rem;
        font-weight: 600;
      }

      p {
        margin-top: 2px;
        color: rgba(255, 255, 255, 0.58);
        font-size: 0.76rem;
      }
    }
  }

  .research {
    margin-top: 20px;

    .section-title {
      display: flex;
      align-items: center;
      gap: 8px;

      span {
        width: 18px;
        height: 2px;
        border-radius: 2px;
        background: rgba(255, 199, 151, 0.76);
      }

      h3 {
        font-size: 0.9rem;
        font-weight: 600;
      }
    }

    ul {
      display: grid;
      gap: 8px;
      margin-top: 11px;
      padding: 0;
      list-style: none;

      li {
        position: relative;
        padding-left: 16px;
        color: rgba(255, 255, 255, 0.78);
        font-size: 0.82rem;
        line-height: 1.55;

        &::before {
          content: "";
          position: absolute;
          top: 0.6em;
          left: 0;
          width: 5px;
          height: 5px;
          border-radius: 50%;
          background: rgba(255, 199, 151, 0.74);
          box-shadow: 0 0 8px rgba(255, 184, 127, 0.4);
        }
      }
    }
  }

  .profile-footer {
    display: flex;
    align-items: center;
    justify-content: space-between;
    gap: 16px;
    margin-top: 20px;
    padding-top: 14px;
    border-top: 1px solid rgba(255, 255, 255, 0.08);

    span {
      color: rgba(255, 225, 200, 0.52);
      font-size: 0.7rem;
      letter-spacing: 0.08em;
      text-transform: uppercase;
    }

    a {
      color: rgba(255, 241, 228, 0.84);
      font-size: 0.78rem;
      white-space: nowrap;
    }
  }

  @media (max-width: 920px) {
    padding: 20px;

    .roles {
      grid-template-columns: 1fr;
    }
  }
}
</style>

# 🔍 네이버 블로그 iframe 처리 가이드

네이버 블로그는 **iframe 구조**로 되어있어 일반적인 방법으로는 데이터를 가져올 수 없습니다.
개발자에게 이 문서를 전달하여 정확한 구현을 요청하세요.

## ⚠️ 문제 상황

### 네이버 블로그의 특수성
```
https://blog.naver.com/userid
├── 메인 페이지 (겉 프레임)
└── #mainFrame (iframe) ← 실제 콘텐츠가 여기 있음!
    └── 블로그 이웃 수 정보
```

**일반 스크래핑으로는 iframe 내부 접근 불가!**

---

## 🛠️ 해결 방법: Playwright 필수

### 개발자에게 전달할 내용:

> "네이버 블로그는 iframe 구조라서 **Playwright**나 **Puppeteer** 같은 브라우저 자동화 도구가 필수입니다.
> 일반 fetch나 axios로는 이웃 수를 가져올 수 없습니다."

---

## 📝 구현 코드 (복사해서 전달)

### 1. 데스크톱 네이버 블로그 (iframe 있음)

```javascript
// 🚨 이 코드는 Playwright가 설치되어 있어야 작동합니다!
// npm install playwright
// npx playwright install

const { chromium } = require('playwright');

async function getNaverBlogFollowers(blogUrl) {
    const browser = await chromium.launch({ headless: true });
    
    try {
        const page = await browser.newPage();
        await page.goto(blogUrl, { waitUntil: 'networkidle' });
        
        // 🔑 핵심: iframe 대기 및 진입
        await page.waitForSelector('#mainFrame', { timeout: 10000 });
        const frameHandle = await page.$('#mainFrame');
        const frame = await frameHandle.contentFrame();
        
        if (!frame) {
            throw new Error('iframe을 찾을 수 없습니다');
        }
        
        // iframe 내부에서 이웃 수 찾기
        const followerCount = await frame.evaluate(() => {
            // 방법 1: BuddyMe 링크 내부의 em 태그
            const buddyLink = document.querySelector('a[href*="BuddyMe"] em');
            if (buddyLink) {
                const text = buddyLink.textContent.trim();
                return parseInt(text.replace(/,/g, '')) || 0;
            }
            
            // 방법 2: 이웃이라는 텍스트 근처의 em 태그
            const emTags = document.querySelectorAll('em');
            for (const em of emTags) {
                const parent = em.parentElement;
                if (parent && parent.textContent.includes('이웃')) {
                    const text = em.textContent.trim();
                    if (/^\d{1,3}(,\d{3})*$/.test(text)) {
                        return parseInt(text.replace(/,/g, '')) || 0;
                    }
                }
            }
            
            return 0;
        });
        
        await browser.close();
        return followerCount;
        
    } catch (error) {
        await browser.close();
        throw error;
    }
}
```

### 2. 모바일 네이버 블로그 (iframe 없음)

```javascript
async function getMobileNaverBlogFollowers(mobileUrl) {
    const browser = await chromium.launch({ headless: true });
    
    try {
        const page = await browser.newPage();
        await page.goto(mobileUrl, { waitUntil: 'networkidle' });
        
        // 모바일은 iframe 없이 직접 접근 가능
        await page.waitForSelector('.buddy__fw6Uo', { timeout: 10000 });
        
        const followerCount = await page.evaluate(() => {
            // 제공된 정확한 셀렉터
            const element = document.querySelector('.buddy__fw6Uo');
            if (element) {
                const text = element.textContent.trim();
                const match = text.match(/(\d{1,3}(?:,\d{3})*)\s*명/);
                if (match) {
                    return parseInt(match[1].replace(/,/g, '')) || 0;
                }
            }
            return 0;
        });
        
        await browser.close();
        return followerCount;
        
    } catch (error) {
        await browser.close();
        throw error;
    }
}
```

### 3. 통합 함수 (자동 구분)

```javascript
async function getNaverBlogFollowersAuto(url) {
    // m.blog.naver.com인지 blog.naver.com인지 자동 구분
    if (url.includes('m.blog.naver.com')) {
        return await getMobileNaverBlogFollowers(url);
    } else {
        return await getNaverBlogFollowers(url);
    }
}

// 사용 예시
const followers = await getNaverBlogFollowersAuto('https://blog.naver.com/userid');
console.log(`이웃 수: ${followers}명`);
```

---

## 🎯 개발자에게 요청할 사항

### 필수 요구사항:
1. **Playwright 설치**
   ```bash
   npm install playwright
   npx playwright install chromium
   ```

2. **iframe 처리 로직 구현**
   - `#mainFrame` iframe 진입
   - `contentFrame()` 메서드 사용
   - iframe 내부에서 데이터 추출

3. **모바일/데스크톱 구분 처리**
   - URL로 자동 구분
   - 각각 다른 추출 로직 적용

### 체크 포인트:
- [ ] Playwright 설치 완료?
- [ ] iframe 진입 코드 있음?
- [ ] 모바일 URL도 처리 가능?
- [ ] 에러 처리 (iframe 못 찾을 때)?

---

## 💬 개발자와 대화 예시

**당신**: 
> "네이버 블로그 이웃 수를 가져오려는데, iframe 때문에 일반 방법으로 안 되더라구요. 
> Playwright로 iframe 내부 접근해서 가져와야 한대요. 
> 여기 가이드 문서 있으니 참고해주세요."

**개발자가 물어볼 수 있는 질문들**:

Q: "iframe ID가 뭔가요?"
> A: "#mainFrame 입니다"

Q: "이웃 수가 정확히 어디 있나요?"
> A: "iframe 내부의 'BuddyMe' 링크 안의 em 태그, 또는 '이웃'이라는 텍스트 근처 em 태그에 있습니다"

Q: "모바일 버전도 있나요?"
> A: "네, m.blog.naver.com은 iframe 없이 .buddy__fw6Uo 클래스에 있습니다"

---

## 🚨 주의사항

1. **일반 HTTP 요청으로는 불가능**
   - fetch ❌
   - axios ❌
   - cheerio ❌

2. **브라우저 자동화 도구 필수**
   - Playwright ✅
   - Puppeteer ✅
   - Selenium ✅

3. **서버 리소스 고려**
   - 브라우저 실행은 메모리 많이 사용
   - 동시 요청 제한 필요
   - 헤드리스 모드 사용 권장

---

## 📊 예상 결과

```javascript
// 입력
'https://blog.naver.com/example123'

// 출력
{
  platform: '네이버 블로그',
  followers: 2298,
  status: '통과',  // 300명 이상이면 통과
  minRequirement: 300
}
```

---

## 🔗 참고 자료

- [Playwright 공식 문서 - iframe 처리](https://playwright.dev/docs/frames)
- [완전한 구현 예제 (GitHub)](https://github.com/stresspoon/auto-sns/blob/main/server-playwright.js#L50-L130)

이 문서를 개발자에게 전달하면 정확히 구현할 수 있을 것입니다! 🎯
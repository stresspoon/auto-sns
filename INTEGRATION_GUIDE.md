# 🔌 기존 웹앱에 SNS 팔로워 기능 통합하기

별도 앱이 아닌 **기존 웹앱 내부에** SNS 팔로워 확인 기능을 추가하는 방법입니다.

## 📋 통합 시나리오별 가이드

### 시나리오 1: Express.js 기반 웹앱에 추가

#### 1.1 기존 서버 파일에 라우트 추가
**📁 당신의 `app.js` 또는 `server.js`에 추가:**

```javascript
// 기존 import들...
const { chromium } = require('playwright');

// 기존 미들웨어들...

// ✨ SNS 스크래핑 라우트 추가
app.get('/api/sns-check', async (req, res) => {
    const { url } = req.query;
    if (!url) {
        return res.status(400).json({ error: 'URL required' });
    }

    let browser = null;
    try {
        browser = await chromium.launch({ headless: true });
        const context = await browser.newContext({
            userAgent: 'Mozilla/5.0 (Windows NT 10.0; Win64; x64) AppleWebKit/537.36',
            locale: 'ko-KR'
        });
        
        const page = await context.newPage();
        await page.goto(url, { waitUntil: 'networkidle', timeout: 30000 });
        await page.waitForTimeout(3000);
        
        const html = await page.content();
        await browser.close();
        
        res.json({ html: html });
    } catch (error) {
        if (browser) await browser.close();
        res.status(500).json({ error: error.message });
    }
});

// 기존 라우트들...
```

#### 1.2 프론트엔드 JavaScript에 추가
**📁 당신의 `main.js` 또는 프론트엔드 JS 파일에 추가:**

```javascript
// ✨ SNS 팔로워 확인 기능 추가
class SNSChecker {
    // URL 정규화
    normalizeUrl(input) {
        const trimmedInput = input.trim();
        if (trimmedInput.startsWith('http://') || trimmedInput.startsWith('https://')) {
            return trimmedInput;
        }
        if (trimmedInput.startsWith('@')) {
            return `https://www.threads.net/@${trimmedInput.substring(1)}`;
        }
        if (/^[a-zA-Z0-9_.]+$/.test(trimmedInput)) {
            return `https://www.instagram.com/${trimmedInput}/`;
        }
        return `https://blog.naver.com/${trimmedInput}`;
    }

    // 플랫폼 감지
    detectPlatform(url) {
        if (url.includes('blog.naver.com') || url.includes('m.blog.naver.com')) return 'blog';
        if (url.includes('instagram.com')) return 'instagram';
        if (url.includes('threads.net') || url.includes('threads.com')) return 'threads';
        return null;
    }

    // Instagram 팔로워 추출
    extractInstagramFollowers(html) {
        // Meta 태그에서 팔로워 찾기
        const metaMatch = html.match(/<meta[^>]*property="og:description"[^>]*content="([^"]*)"/i);
        if (metaMatch) {
            const content = metaMatch[1];
            const followerMatch = content.match(/([\d,]+\.?\d*[KMk]?)\s*[Ff]ollowers/);
            if (followerMatch) {
                let number = followerMatch[1];
                if (number.includes('K')) {
                    number = parseFloat(number.replace(/[Kk,]/g, '')) * 1000;
                } else if (number.includes('M')) {
                    number = parseFloat(number.replace(/[Mm,]/g, '')) * 1000000;
                } else {
                    number = parseInt(number.replace(/,/g, ''));
                }
                return parseInt(number) || 0;
            }
        }
        return 0;
    }

    // Threads 팔로워 추출
    extractThreadsFollowers(html) {
        // title 속성에서 정확한 숫자 찾기
        const titleMatches = [];
        const titlePattern = /title="([\d,]+)"/g;
        let match;
        while ((match = titlePattern.exec(html)) !== null) {
            const num = parseInt(match[1].replace(/,/g, ''));
            if (num > 100 && num < 10000000) {
                titleMatches.push(num);
            }
        }
        if (titleMatches.length > 0) {
            return Math.max(...titleMatches);
        }
        return 0;
    }

    // 네이버 블로그 이웃 추출
    extractBlogFollowers(html) {
        // 모바일 패턴
        const mobileMatch = html.match(/>([\d,]+)명의\s*이웃</i);
        if (mobileMatch) {
            return parseInt(mobileMatch[1].replace(/,/g, '')) || 0;
        }
        // 데스크톱 패턴
        const desktopMatch = html.match(/이웃\s*<em[^>]*>([\d,]+)<\/em>/i);
        if (desktopMatch) {
            return parseInt(desktopMatch[1].replace(/,/g, '')) || 0;
        }
        return 0;
    }

    // 메인 체크 함수
    async checkFollowers(input) {
        const url = this.normalizeUrl(input);
        const platform = this.detectPlatform(url);
        
        if (!platform) {
            throw new Error('지원하지 않는 플랫폼');
        }

        // 기존 서버의 API 엔드포인트 호출
        const response = await fetch(`/api/sns-check?url=${encodeURIComponent(url)}`);
        const data = await response.json();
        
        if (data.error) {
            throw new Error(data.error);
        }

        let followers = 0;
        if (platform === 'instagram') {
            followers = this.extractInstagramFollowers(data.html);
        } else if (platform === 'threads') {
            followers = this.extractThreadsFollowers(data.html);
        } else if (platform === 'blog') {
            followers = this.extractBlogFollowers(data.html);
        }

        const minRequirement = platform === 'instagram' ? 1000 : 
                              platform === 'blog' ? 300 : 500;

        return {
            platform: platform,
            followers: followers,
            status: followers >= minRequirement ? '통과' : '미달',
            minRequirement: minRequirement
        };
    }
}

// 전역 인스턴스 생성
window.snsChecker = new SNSChecker();
```

---

### 시나리오 2: React/Vue/Angular 컴포넌트로 추가

#### React 컴포넌트 예제
**📁 `SNSChecker.jsx` 컴포넌트 생성:**

```jsx
import React, { useState } from 'react';

// SNS 체크 유틸리티 함수들
const snsUtils = {
    normalizeUrl(input) {
        // 위의 normalizeUrl 함수 내용
    },
    
    detectPlatform(url) {
        // 위의 detectPlatform 함수 내용
    },
    
    extractFollowers(html, platform) {
        // 각 플랫폼별 추출 로직
    }
};

// React 컴포넌트
function SNSChecker() {
    const [input, setInput] = useState('');
    const [result, setResult] = useState(null);
    const [loading, setLoading] = useState(false);

    const handleCheck = async () => {
        setLoading(true);
        try {
            const url = snsUtils.normalizeUrl(input);
            const platform = snsUtils.detectPlatform(url);
            
            // 백엔드 API 호출
            const response = await fetch(`/api/sns-check?url=${encodeURIComponent(url)}`);
            const data = await response.json();
            
            const followers = snsUtils.extractFollowers(data.html, platform);
            const minReq = platform === 'instagram' ? 1000 : 
                          platform === 'blog' ? 300 : 500;
            
            setResult({
                platform,
                followers,
                status: followers >= minReq ? '통과' : '미달'
            });
        } catch (error) {
            console.error(error);
        } finally {
            setLoading(false);
        }
    };

    return (
        <div className="sns-checker">
            <input 
                type="text" 
                value={input}
                onChange={(e) => setInput(e.target.value)}
                placeholder="아이디 또는 URL 입력"
            />
            <button onClick={handleCheck} disabled={loading}>
                {loading ? '확인 중...' : '팔로워 확인'}
            </button>
            
            {result && (
                <div className="result">
                    <p>플랫폼: {result.platform}</p>
                    <p>팔로워: {result.followers}명</p>
                    <p>상태: {result.status}</p>
                </div>
            )}
        </div>
    );
}

export default SNSChecker;
```

---

### 시나리오 3: 기존 폼에 기능 추가

#### 기존 회원가입/지원 폼에 SNS 검증 추가
**📁 기존 폼 처리 코드에 추가:**

```javascript
// 기존 폼 submit 핸들러
document.getElementById('applicationForm').addEventListener('submit', async (e) => {
    e.preventDefault();
    
    // 기존 폼 데이터
    const formData = new FormData(e.target);
    
    // ✨ SNS 검증 추가
    const snsUrls = {
        instagram: formData.get('instagram'),
        threads: formData.get('threads'),
        blog: formData.get('blog')
    };
    
    const snsResults = {};
    let allPassed = true;
    
    for (const [platform, url] of Object.entries(snsUrls)) {
        if (url) {
            try {
                const result = await snsChecker.checkFollowers(url);
                snsResults[platform] = result;
                if (result.status === '미달') {
                    allPassed = false;
                }
            } catch (error) {
                snsResults[platform] = { error: error.message };
                allPassed = false;
            }
        }
    }
    
    // SNS 조건 확인
    if (!allPassed) {
        alert('SNS 팔로워 조건을 충족하지 못했습니다.');
        // 결과 표시
        displaySNSResults(snsResults);
        return;
    }
    
    // 기존 폼 제출 로직...
});
```

---

### 시나리오 4: 관리자 대시보드에 추가

#### 지원자 목록 테이블에 SNS 검증 컬럼 추가
**📁 관리자 페이지 JavaScript에 추가:**

```javascript
// 지원자 목록 테이블에 SNS 체크 버튼 추가
function addSNSCheckToTable() {
    const table = document.getElementById('applicantsTable');
    const rows = table.querySelectorAll('tbody tr');
    
    rows.forEach(row => {
        // SNS 체크 버튼 셀 추가
        const checkCell = document.createElement('td');
        const checkBtn = document.createElement('button');
        checkBtn.textContent = 'SNS 확인';
        checkBtn.onclick = async () => {
            const instagram = row.dataset.instagram;
            const threads = row.dataset.threads;
            const blog = row.dataset.blog;
            
            const results = [];
            if (instagram) results.push(await snsChecker.checkFollowers(instagram));
            if (threads) results.push(await snsChecker.checkFollowers(threads));
            if (blog) results.push(await snsChecker.checkFollowers(blog));
            
            // 결과 표시
            const allPassed = results.every(r => r.status === '통과');
            row.style.backgroundColor = allPassed ? '#d4edda' : '#f8d7da';
        };
        
        checkCell.appendChild(checkBtn);
        row.appendChild(checkCell);
    });
}
```

---

## 🎯 통합 체크리스트

### 백엔드 통합
- [ ] 기존 서버 파일에 `/api/sns-check` 라우트 추가
- [ ] `playwright` 패키지 설치 (`npm install playwright`)
- [ ] Playwright 브라우저 설치 (`npx playwright install`)

### 프론트엔드 통합
- [ ] SNSChecker 클래스 또는 유틸리티 함수 추가
- [ ] 기존 폼/UI에 SNS 입력 필드 추가
- [ ] 결과 표시 UI 추가

### 테스트
- [ ] 아이디만 입력 → URL 변환 테스트
- [ ] 각 플랫폼별 팔로워 추출 테스트
- [ ] 조건 통과/미달 판정 테스트

---

## 💡 핵심 포인트

1. **별도 서버 X** - 기존 서버에 라우트 추가
2. **별도 페이지 X** - 기존 UI에 기능 통합
3. **모듈화** - SNSChecker 클래스로 재사용 가능
4. **점진적 적용** - 필요한 부분만 선택적 통합

이제 기존 웹앱을 그대로 유지하면서 SNS 팔로워 확인 기능만 추가할 수 있습니다! 🚀
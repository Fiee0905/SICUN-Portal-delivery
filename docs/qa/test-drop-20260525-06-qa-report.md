# QA Report: test-drop/20260525-06

## Test Target

- Repository: `Fiee0905/SICUN-Portal-delivery`
- Delivery branch: `test-drop/20260525-06`
- Tested HEAD: `b251cda8ad71925825231f5afd302e83c16c4189`
- Test date: 2026-05-26
- Tester: Hermes QA / qa-pm

## Acceptance Conclusion

**Not accepted / 不通过。**

Main blocker: CAS login callback is not implemented, so the core authentication flow cannot close.

## GitHub Issues Filed

| Issue | Severity | Type | Summary |
|---|---|---|---|
| https://github.com/Fiee0905/SICUN-Portal-delivery/issues/1 | P1 | Bug | CAS callback 未实现，CAS 登录流程无法闭环 |
| https://github.com/Fiee0905/SICUN-Portal-delivery/issues/2 | P2 | Bug | 课程级别筛选实际使用课程分类数据，筛选语义错误 |
| https://github.com/Fiee0905/SICUN-Portal-delivery/issues/3 | Medium | Suggestion | 修复 `integration/mock-server` moderate npm audit 漏洞 |
| https://github.com/Fiee0905/SICUN-Portal-delivery/issues/4 | Low | Suggestion | 避免 `docker-compose` 固定 `container_name` 导致 QA 环境冲突 |

## Key Findings

### 1. P1: CAS callback is not implemented

File:

```text
backend/src/main/java/com/edu/portal/auth/controller/AuthController.java
```

Observed implementation:

```java
@PostMapping("/cas/callback")
public ApiResponse<LoginResponse> casCallback(@Valid @RequestBody CasCallbackRequest request) {
    throw new BusinessException(401, "CAS ticket validation is not configured");
}
```

Impact:

- CAS ticket cannot be validated.
- Application login session/token cannot be created through CAS.
- Core login flow is blocked.

Tracking issue:

- https://github.com/Fiee0905/SICUN-Portal-delivery/issues/1

### 2. P2: Course level filter uses category data

Files:

```text
frontend/src/views/portal/CoursesView.vue
frontend/src/api/client.ts
backend/src/main/java/com/edu/portal/portal/controller/PortalController.java
```

Observed backend endpoint:

```java
@GetMapping("/course-levels")
public ApiResponse<List<String>> courseLevels(HttpServletRequest request) {
    return ApiResponse.ok(aggregateCourseValues(request, Course::getCategory));
}
```

Impact:

- UI says course level, but returned values are course categories.
- Filter semantics are misleading.
- Course filter acceptance should not pass until the domain meaning is aligned.

Tracking issue:

- https://github.com/Fiee0905/SICUN-Portal-delivery/issues/2

## Environment / Execution Notes

Passed checks:

- Frontend dependency install.
- Frontend production build.
- Database schema / seed verification with isolated QA containers.
- Integration mock server startup and smoke API checks.

Blocked checks:

- Backend Maven tests were blocked because the local QA environment did not have Java / `JAVA_HOME` configured.
- Full frontend-backend integration was blocked because backend startup could not be completed in this environment.

## Recommendation

Development team should fix issue #1 first because it blocks the authentication acceptance gate. After a new `test-drop/*` branch is published, QA should retest only the new delivery branch according to `docs/HERMES_TEST_WORKFLOW.md`.

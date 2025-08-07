# Strapi 5 Populate and Filtering Guide

## Overview

Strapi 5 provides powerful populate and filtering capabilities for controlling API responses. By default, Strapi returns only top-level fields - relations must be explicitly populated. This design optimizes performance and gives developers granular control over data retrieval.

## Population Strategies

### 1. Basic Population (Wildcard)

Simple population of all first-level relations:

```javascript
// Query parameter
?populate=*

// JavaScript fetch
const response = await fetch('/api/articles?populate=*');
```

**Pros**: Quick setup for development
**Cons**: Returns more data than needed, less performant

### 2. Granular Population

Specify exactly which relations and fields to populate:

```javascript
import qs from 'qs';

const query = qs.stringify({
  populate: {
    cover: { 
      fields: ["url", "alternativeText"] 
    },
    author: { 
      populate: { 
        avatar: { 
          fields: ["url", "alternativeText"] 
        }
      },
      fields: ["name", "email"]
    },
    categories: {
      fields: ["name", "slug"]
    }
  }
}, { encodeValuesOnly: true });

const response = await fetch(`/api/articles?${query}`);
```

### 3. Using Query String Builder

For complex population structures, use the `qs` library:

```bash
npm install qs
```

```typescript
import qs from 'qs';

const buildPopulateQuery = (populate: any) => {
  return qs.stringify({ populate }, { encodeValuesOnly: true });
};

// Example usage
const populateConfig = {
  cover: {
    fields: ["url", "alternativeText", "caption"]
  },
  author: {
    populate: {
      avatar: { fields: ["url", "alternativeText"] },
      social: { fields: ["twitter", "linkedin"] }
    },
    fields: ["name", "bio"]
  }
};

const query = buildPopulateQuery(populateConfig);
const articles = await fetch(`/api/articles?${query}`);
```

## Filtering Capabilities

### Basic Operators

```typescript
// Equal
?filters[title][$eq]=Hello World

// Not equal
?filters[status][$ne]=draft

// Greater than / Less than
?filters[price][$gt]=50
?filters[price][$lt]=100

// Contains (case-sensitive)
?filters[title][$contains]=Strapi

// Case-insensitive contains
?filters[title][$containsi]=strapi

// Starts with / Ends with
?filters[slug][$startsWith]=strapi
?filters[slug][$endsWith]=guide

// In array
?filters[category][$in][0]=tech&filters[category][$in][1]=tutorial

// Null checks
?filters[publishedAt][$notNull]=true
?filters[draftField][$null]=true
```

### Complex Filtering with qs

```typescript
import qs from 'qs';

const filterQuery = qs.stringify({
  filters: {
    $and: [
      { publishedAt: { $notNull: true } },
      { author: { name: { $eq: "John Doe" } } },
      {
        $or: [
          { category: { name: { $eq: "tech" } } },
          { category: { name: { $eq: "tutorial" } } }
        ]
      }
    ]
  }
}, { encodeValuesOnly: true });
```

## Route-Based Middleware Approach

### Creating Populate Middleware

1. **Generate middleware**:
```bash
cd server
npx strapi generate middleware populate
```

2. **Configure middleware** (`src/middlewares/populate.ts`):
```typescript
import type { Core } from '@strapi/strapi';

const populate = {
  cover: {
    fields: ["url", "alternativeText"],
  },
  author: {
    populate: {
      avatar: {
        fields: ["url", "alternativeText"],
      },
    },
    fields: ["name", "bio"]
  },
  categories: {
    fields: ["name", "slug"]
  }
};

export default (config: any, { strapi }: { strapi: Core.Strapi }) => {
  return async (ctx: any, next: any) => {
    // Apply default population if no populate query exists
    if (!ctx.query.populate) {
      ctx.query.populate = populate;
    }
    await next();
  };
};
```

3. **Apply to specific routes** (`src/api/article/routes/article.ts`):
```typescript
export default {
  routes: [
    {
      method: 'GET',
      path: '/articles',
      handler: 'article.find',
      config: {
        middlewares: ['api::article.populate'],
      },
    },
    {
      method: 'GET',
      path: '/articles/:id',
      handler: 'article.findOne',
      config: {
        middlewares: ['api::article.populate'],
      },
    },
  ],
};
```

4. **Register middleware** (`src/middlewares/index.ts`):
```typescript
export { default as populate } from './populate';
```

### Advanced Middleware with Route-Specific Logic

```typescript
export default (config: any, { strapi }: { strapi: Core.Strapi }) => {
  return async (ctx: any, next: any) => {
    const { url } = ctx.request;
    
    // Different population strategies based on route
    if (url.includes('/articles')) {
      ctx.query.populate = {
        cover: { fields: ["url", "alternativeText"] },
        author: { 
          populate: { avatar: { fields: ["url"] } },
          fields: ["name"]
        }
      };
    } else if (url.includes('/products')) {
      ctx.query.populate = {
        images: { fields: ["url", "alternativeText"] },
        category: { fields: ["name", "slug"] },
        variants: { populate: "*" }
      };
    }
    
    await next();
  };
};
```

## Best Practices

### 1. Performance Optimization

```typescript
// ❌ Avoid - Returns too much data
const articles = await fetch('/api/articles?populate=*');

// ✅ Good - Specific fields only
const articles = await fetch('/api/articles?' + qs.stringify({
  populate: {
    cover: { fields: ["url", "alternativeText"] },
    author: { fields: ["name"] }
  },
  fields: ["title", "slug", "publishedAt"]
}, { encodeValuesOnly: true }));
```

### 2. Consistent API Responses

Use middleware to ensure consistent population across your application:

```typescript
// Centralized population configuration
const populationConfigs = {
  article: {
    cover: { fields: ["url", "alternativeText"] },
    author: { 
      fields: ["name"],
      populate: { avatar: { fields: ["url"] } }
    }
  },
  product: {
    images: { fields: ["url", "alternativeText"] },
    category: { fields: ["name", "slug"] }
  }
};
```

### 3. Type Safety with TypeScript

```typescript
interface PopulateConfig {
  [key: string]: {
    fields?: string[];
    populate?: PopulateConfig;
  };
}

const createPopulateQuery = (config: PopulateConfig): string => {
  return qs.stringify({ populate: config }, { encodeValuesOnly: true });
};
```

## Common Patterns

### Blog Articles
```typescript
const articlePopulate = {
  cover: { 
    fields: ["url", "alternativeText", "caption"] 
  },
  author: {
    fields: ["name", "bio"],
    populate: {
      avatar: { fields: ["url", "alternativeText"] }
    }
  },
  categories: {
    fields: ["name", "slug", "color"]
  }
};
```

### E-commerce Products
```typescript
const productPopulate = {
  images: { 
    fields: ["url", "alternativeText"] 
  },
  category: {
    fields: ["name", "slug"],
    populate: {
      parent: { fields: ["name", "slug"] }
    }
  },
  variants: {
    fields: ["size", "color", "price", "stock"],
    populate: {
      images: { fields: ["url", "alternativeText"] }
    }
  }
};
```

### User Profiles
```typescript
const userPopulate = {
  avatar: { 
    fields: ["url", "alternativeText"] 
  },
  role: {
    fields: ["name", "type"]
  },
  preferences: {
    fields: ["theme", "language", "notifications"]
  }
};
```

## Programmatic Usage in Controllers

```typescript
// In a custom controller
export default createCoreController('api::article.article', ({ strapi }) => ({
  async find(ctx) {
    const { data, meta } = await strapi.entityService.findMany('api::article.article', {
      filters: {
        publishedAt: { $notNull: true }
      },
      populate: {
        cover: { fields: ['url', 'alternativeText'] },
        author: { 
          fields: ['name'],
          populate: { avatar: { fields: ['url'] } }
        }
      },
      sort: { publishedAt: 'desc' },
      pagination: {
        page: ctx.query.page || 1,
        pageSize: ctx.query.pageSize || 10
      }
    });

    return { data, meta };
  }
}));
```


## Key Takeaways

1. **Default Behavior**: Strapi 5 returns only top-level fields by default
2. **Explicit Population**: Relations must be explicitly requested
3. **Performance**: Granular control prevents over-fetching
4. **Middleware**: Route-based middleware provides consistent defaults
5. **Query String**: Use `qs` library for complex population structures
6. **Type Safety**: Leverage TypeScript for better development experience
# Contributing to VisionGrade

Thank you for your interest in contributing to VisionGrade! This guide will help you get started with contributing to our Student Performance Analysis System.

## 🤝 Ways to Contribute

### Code Contributions
- **Bug Fixes**: Fix reported issues
- **New Features**: Implement requested features
- **Performance Improvements**: Optimize existing code
- **Security Enhancements**: Improve system security
- **Test Coverage**: Add or improve tests

### Non-Code Contributions
- **Documentation**: Improve guides and API docs
- **Bug Reports**: Report issues with detailed information
- **Feature Requests**: Suggest new functionality
- **UI/UX Feedback**: Provide design suggestions
- **Translation**: Help with internationalization

## 🚀 Getting Started

### 1. Fork and Clone
```bash
# Fork the repository on GitHub
# Then clone your fork
git clone https://github.com/YOUR_USERNAME/visiongrade.git
cd visiongrade

# Add upstream remote
git remote add upstream https://github.com/original-owner/visiongrade.git
```

### 2. Development Setup
```bash
# Install dependencies
npm run install:all

# Copy environment files
cp backend/.env.example backend/.env
cp ml-service/.env.example ml-service/.env

# Start development environment
npm run dev
```

### 3. Create a Branch
```bash
# Create and switch to a new branch
git checkout -b feature/your-feature-name

# Or for bug fixes
git checkout -b fix/issue-description
```

## 📝 Development Guidelines

### Code Style

#### JavaScript/TypeScript
- **ESLint**: Follow the configured ESLint rules
- **Prettier**: Use Prettier for code formatting
- **Naming**: Use camelCase for variables and functions
- **Constants**: Use UPPER_SNAKE_CASE for constants
- **Comments**: Write clear, concise comments

```javascript
// Good
const calculateStudentGPA = (marks) => {
  // Calculate GPA based on marks array
  return marks.reduce((sum, mark) => sum + mark.grade, 0) / marks.length;
};

// Bad
const calc = (m) => m.reduce((s, x) => s + x.g, 0) / m.length;
```

#### Python
- **PEP 8**: Follow Python style guidelines
- **Type Hints**: Use type hints for function parameters
- **Docstrings**: Write comprehensive docstrings
- **Imports**: Organize imports properly

```python
# Good
def predict_performance(student_data: Dict[str, Any]) -> Dict[str, float]:
    """
    Predict student performance based on historical data.
    
    Args:
        student_data: Dictionary containing student information
        
    Returns:
        Dictionary with prediction results and confidence scores
    """
    # Implementation here
    pass
```

### Database Changes
- **Migrations**: Always create migrations for schema changes
- **Rollback**: Ensure migrations can be rolled back
- **Data Integrity**: Maintain referential integrity
- **Indexing**: Add appropriate indexes for performance

```javascript
// Example migration
module.exports = {
  up: async (queryInterface, Sequelize) => {
    await queryInterface.createTable('StudentPredictions', {
      id: {
        allowNull: false,
        autoIncrement: true,
        primaryKey: true,
        type: Sequelize.INTEGER
      },
      studentId: {
        type: Sequelize.INTEGER,
        allowNull: false,
        references: {
          model: 'Students',
          key: 'id'
        }
      },
      // ... other fields
    });
  },
  
  down: async (queryInterface, Sequelize) => {
    await queryInterface.dropTable('StudentPredictions');
  }
};
```

## 🧪 Testing

### Running Tests
```bash
# Frontend tests
cd frontend && npm test

# Backend tests
cd backend && npm test

# ML service tests
cd ml-service && pytest

# All tests
npm run test:all
```

### Writing Tests

#### Frontend Tests (Jest + React Testing Library)
```javascript
import { render, screen, fireEvent } from '@testing-library/react';
import StudentDashboard from '../StudentDashboard';

describe('StudentDashboard', () => {
  test('displays student information correctly', () => {
    const mockStudent = {
      name: 'John Doe',
      rollNumber: 'CS2021001',
      cgpa: 8.5
    };
    
    render(<StudentDashboard student={mockStudent} />);
    
    expect(screen.getByText('John Doe')).toBeInTheDocument();
    expect(screen.getByText('CS2021001')).toBeInTheDocument();
    expect(screen.getByText('8.5')).toBeInTheDocument();
  });
});
```

#### Backend Tests (Jest + Supertest)
```javascript
const request = require('supertest');
const app = require('../app');

describe('Student API', () => {
  test('GET /api/students/dashboard returns student data', async () => {
    const token = await getAuthToken(); // Helper function
    
    const response = await request(app)
      .get('/api/students/dashboard')
      .set('Authorization', `Bearer ${token}`)
      .expect(200);
      
    expect(response.body.success).toBe(true);
    expect(response.body.data).toHaveProperty('student');
  });
});
```

#### ML Service Tests (Pytest)
```python
import pytest
from services.prediction_service import PredictionService

class TestPredictionService:
    def test_predict_performance_valid_data(self):
        service = PredictionService()
        student_data = {
            'marks': [85, 90, 78, 92],
            'attendance': 0.85,
            'semester': 6
        }
        
        result = service.predict_performance(student_data)
        
        assert 'prediction' in result
        assert 'confidence' in result
        assert 0 <= result['confidence'] <= 1
```

## 📋 Pull Request Process

### 1. Before Submitting
- [ ] Code follows style guidelines
- [ ] Tests pass locally
- [ ] New tests added for new functionality
- [ ] Documentation updated if needed
- [ ] No merge conflicts with main branch

### 2. Pull Request Template
```markdown
## Description
Brief description of changes made.

## Type of Change
- [ ] Bug fix (non-breaking change which fixes an issue)
- [ ] New feature (non-breaking change which adds functionality)
- [ ] Breaking change (fix or feature that would cause existing functionality to not work as expected)
- [ ] Documentation update

## Testing
- [ ] Unit tests pass
- [ ] Integration tests pass
- [ ] Manual testing completed

## Screenshots (if applicable)
Add screenshots to help explain your changes.

## Checklist
- [ ] My code follows the style guidelines
- [ ] I have performed a self-review of my code
- [ ] I have commented my code, particularly in hard-to-understand areas
- [ ] I have made corresponding changes to the documentation
- [ ] My changes generate no new warnings
- [ ] I have added tests that prove my fix is effective or that my feature works
```

### 3. Review Process
1. **Automated Checks**: CI/CD pipeline runs tests
2. **Code Review**: Maintainers review the code
3. **Feedback**: Address any requested changes
4. **Approval**: Get approval from maintainers
5. **Merge**: Changes are merged into main branch

## 🐛 Bug Reports

### Before Reporting
- Check existing issues to avoid duplicates
- Try to reproduce the bug consistently
- Test with the latest version

### Bug Report Template
```markdown
**Bug Description**
A clear and concise description of what the bug is.

**To Reproduce**
Steps to reproduce the behavior:
1. Go to '...'
2. Click on '....'
3. Scroll down to '....'
4. See error

**Expected Behavior**
A clear and concise description of what you expected to happen.

**Screenshots**
If applicable, add screenshots to help explain your problem.

**Environment:**
- OS: [e.g. Windows 10, macOS 11.0, Ubuntu 20.04]
- Browser: [e.g. Chrome 96, Firefox 95, Safari 15]
- Node.js Version: [e.g. 18.12.0]
- Python Version: [e.g. 3.9.0]

**Additional Context**
Add any other context about the problem here.
```

## 💡 Feature Requests

### Feature Request Template
```markdown
**Is your feature request related to a problem? Please describe.**
A clear and concise description of what the problem is.

**Describe the solution you'd like**
A clear and concise description of what you want to happen.

**Describe alternatives you've considered**
A clear and concise description of any alternative solutions or features you've considered.

**Additional context**
Add any other context or screenshots about the feature request here.

**Implementation Ideas**
If you have ideas about how this could be implemented, please share them.
```

## 🏗️ Architecture Decisions

### Adding New Features
1. **Discuss First**: Open an issue to discuss major features
2. **Design Document**: Create a design document for complex features
3. **API Design**: Follow RESTful principles
4. **Database Design**: Consider performance and scalability
5. **Security**: Ensure proper authentication and authorization

### Breaking Changes
- **Deprecation**: Deprecate old functionality first
- **Migration Guide**: Provide migration instructions
- **Version Bump**: Follow semantic versioning
- **Documentation**: Update all relevant documentation

## 🔒 Security Considerations

### Security Guidelines
- **Input Validation**: Always validate and sanitize inputs
- **Authentication**: Use proper authentication mechanisms
- **Authorization**: Implement role-based access control
- **Secrets**: Never commit secrets or credentials
- **Dependencies**: Keep dependencies updated

### Reporting Security Issues
- **Private Disclosure**: Use GitHub Security Advisories
- **Email**: security@visiongrade.com (if available)
- **No Public Issues**: Don't create public issues for security vulnerabilities

## 📚 Documentation

### Documentation Standards
- **Clear Language**: Write in clear, simple language
- **Examples**: Provide practical examples
- **Up-to-date**: Keep documentation current with code changes
- **Screenshots**: Include screenshots for UI changes

### Types of Documentation
- **API Documentation**: Update OpenAPI specifications
- **User Guides**: Update user-facing documentation
- **Developer Docs**: Update technical documentation
- **README**: Keep README.md current

## 🎉 Recognition

### Contributors
All contributors are recognized in:
- **Contributors List**: GitHub contributors page
- **Release Notes**: Major contributions mentioned
- **Hall of Fame**: Special recognition for significant contributions

### Contribution Types
- **Code**: Bug fixes, features, improvements
- **Documentation**: Guides, API docs, examples
- **Testing**: Test cases, bug reports
- **Design**: UI/UX improvements, mockups
- **Community**: Helping other users, discussions

## 📞 Getting Help

### Communication Channels
- **GitHub Issues**: For bugs and feature requests
- **GitHub Discussions**: For questions and general discussion
- **Code Reviews**: For implementation feedback

### Mentorship
- **First-time Contributors**: We welcome first-time contributors
- **Good First Issues**: Look for "good first issue" labels
- **Mentoring**: Maintainers provide guidance and support

## 📋 Checklist for Maintainers

### Code Review Checklist
- [ ] Code follows style guidelines
- [ ] Tests are comprehensive and pass
- [ ] Documentation is updated
- [ ] Security considerations addressed
- [ ] Performance impact considered
- [ ] Breaking changes documented

### Release Checklist
- [ ] All tests pass
- [ ] Documentation updated
- [ ] Version bumped appropriately
- [ ] Release notes prepared
- [ ] Security review completed

Thank you for contributing to VisionGrade! Your contributions help make education technology better for everyone. 🚀